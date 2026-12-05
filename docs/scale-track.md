# Scale track: distributed training + LLM serving (north star, NOT active)

Status: parked (2026-11-16). Source: a HyperPod-style blueprint from another AI
conversation. Kept here so it isn't lost and doesn't leak into the current platform
scope. The active work is `platform-PRD.md` (P0–P3) and `recsys-PRD.md`.

## Entry criteria (all three must be true before starting)
1. recsys-lite has reached step 3 (deployed and promoted through the gate) and platform-test (T1) passes.
2. The EKS track runs the platform (Terraform cluster + overlays/eks + IRSA + LB
   controller).
3. A concrete GPU workload exists. The likely candidate is an LLM tenant for the
   "AI childcare" product. Its *first* version is probably one vLLM endpoint (or an
   external API), not disaggregated serving. Each layer below has to be justified by
   that workload's actual load, not built ahead of it.

Why gated: the laptop has no GPU and 30 GB RAM, so about 80% of this stack can't
run or teach anything locally. On EKS, GPU instances cost real money per hour
(check current pricing before every session; tear down after, as the Terraform
track already does).

## Blueprint layers, mapped to this platform
| Layer | Components | Where it runs | When |
|---|---|---|---|
| 1. Hardware | NVIDIA GPU Operator, time-slicing/MIG, EFA device plugin, NCCL tuning | EKS GPU node group (Karpenter NodePool) | Scale track S1 |
| 1. Storage | FSx for Lustre for hot datasets/checkpoints; S3 stays the source of truth (MinIO locally) | EKS | Only if S3 throughput is a measured bottleneck |
| 2. Queueing | **Kueue**: ClusterQueue/LocalQueue per tenant, priorities, preemption, borrowing | **Local kind (CPU quotas) → EKS** | **Platform P4 (optional), before this track** |
| 2. Autoscaling | **Karpenter**: GPU + Spot NodePools, consolidation, interruption handling | EKS | S1 (already deferred in `.local-terra`) |
| 3. Distributed exec | **KubeRay** (RayJob/RayCluster/RayService): Ray Data, Tune, Train | **Local CPU (Tune for recsys HPO) → EKS** | **P4 (optional)**, GPU use in S2 |
| 3. Training operators | Kubeflow Trainer (PyTorchJob / TrainJob) | EKS GPU | S2, only when a model needs more than one GPU |
| 4. Parallelism | FSDP first; DeepSpeed / Megatron-LM / 3D parallelism only if FSDP can't fit the model | EKS multi-GPU | S2+ |
| 4. Fault tolerance | PyTorch DCP async checkpoints to S3, Node Problem Detector | EKS | With S2 |
| 5. Edge | Envoy Gateway + Gateway API (not NGINX, since ingress-nginx is retired) | EKS (and local, if migrated) | S3, triggers the Traefik → Envoy revisit (platform-PRD §5) |
| 5. LLM routing | Gateway API Inference Extension (KV-cache / queue-aware routing); NVIDIA Dynamo only at multi-node scale | EKS GPU | S3+ |
| 5. Disaggregated serving | Prefill/decode split, KV transfer over NIXL/EFA | EKS multi-GPU + EFA | Last, only for high-QPS long-context workloads |
| 5. Engines | vLLM (default), Ray Serve for composite pipelines | EKS GPU | S3 |
| Packaging | OCI images + MLflow registry. **Skip DJL containers** (SageMaker-specific) | — | — |

## Proposed sequence once the entry criteria are met
- **S1 GPU substrate:**
  - Karpenter GPU NodePool (Spot allowed for non-serving work) plus the GPU Operator;
  - a smoke test: a single-GPU Job running `nvidia-smi`, then a small PyTorch train
    through Kueue;
  - DCGM exporter → existing Prometheus.
- **S2 training:**
  - a RayJob or PyTorchJob with FSDP on 2 GPUs, checkpointing to S3, resuming after
    a forced node kill.
- **S3 LLM serving tenant:**
  - vLLM behind Envoy Gateway + the Inference Extension, registered via the MLflow
    registry, onboarded with `make tenant`;
  - metrics: TTFT, TPOT, KV-cache utilisation, cost per 1M tokens.
- **S4 advanced:** disaggregated prefill/decode, Dynamo, EFA. Only if S3 load data
  demands it.

Each stage must be verified (and torn down) before the next one starts. Bottom-up
ordering applies *within* this track, not to the platform as a whole.

## Do not import into active work
- The "build bottom-up from GPU infrastructure" working order: on this hardware it
  stalls at layer 1.
- DJL containers, Megatron/3D parallelism, and Dynamo: no workload justifies them
  yet.

## Coverage check against the AI compute reference notes (2026-12-05)
Reference notes: layered GPU platform on Kubernetes with Kueue queuing, Kubeflow
Trainer or Ray, a Python-first SDK, and fault tolerance. Status of each point:

| Note point | Status | Where / gap |
|---|---|---|
| CPU vs GPU node pools, Karpenter, fast GPU spin-down | Covered | S1 (Karpenter GPU pool, consolidation). Gap: separate L4 (inference, small tuning) and H100/H200 (training) pools are not named |
| NVIDIA GPU Operator, DCGM | Covered | S1 |
| Network Operator / EFA for multi-node NCCL | Partial | EFA only in S4. Needed as soon as S2 goes multi-node |
| MIG and time-slicing for shared dev GPUs | Covered | S1 table |
| Kueue ClusterQueues, LocalQueues, borrowing, preemption | Covered, **placement conflict** | Here Kueue is S2 prerequisite with local CPU quotas; PRD §5/§8 make it optional P4. Decide whether it moves into the platform core |
| Gang scheduling (Kueue + Scheduler Plugins or Volcano) | **Gap** | Not mentioned. Needed before any multi-node job |
| Kubeflow Trainer (TrainJob/PyTorchJob), RANK/WORLD_SIZE | Covered | Blueprint layer 3 |
| KubeRay for RL, Ray Data, HPO | Covered | Layer 3, P4 |
| FSx for Lustre for hot data and checkpoints | Covered | Layer 1 storage |
| Stream from S3 (StatefulDataLoader, MosaicML Streaming) | **Gap** | Not mentioned. IRSA for S3 is in #49 |
| /dev/shm memory-backed emptyDir for DataLoader workers | **Gap** | Add to the training template in S2 |
| Node Problem Detector, XID and ECC health | Partial | NPD in S2. Auto-cordon and drain on XID is not specified |
| Spot with SIGTERM handling and async checkpoints | Partial | Checkpoint resume in S2. SIGTERM handling is not specified |
| Python SDK (`client.train(...)`) and notebooks | **Gap** | Not covered. Ties to the G1 golden-path template (#36, #37) |
| Curated golden images (pinned CUDA, NCCL, PyTorch, FlashAttention) | **Gap** | Not covered. Distinct from the tenant repo template |
| Standardization vs flexibility; Spot savings vs checkpoint cost | **Gap** | Trade-offs not recorded yet |

### Proposed additions (not scheduled)
- **Gang scheduling:** pick Kueue with Scheduler Plugins or Volcano. Decide before S2.
- **Training template (S2):** `/dev/shm` emptyDir, SIGTERM handler, async checkpoint to S3,
  and a Spot toleration. Bundle it into the G1 golden path.
- **Python SDK:** a thin wrapper over TrainJob, following the Kubeflow Training SDK
  shape. Build it inside the golden-path work, not in P0–P3.
- **Golden images:** one pinned base image per CUDA and PyTorch pair, built in CI with
  Trivy (#33). Include FlashAttention only when a workload needs it.
- **Health remediation:** a small controller that cordons and drains on repeated XID or
  ECC events. Do this only after DCGM and NPD alerts exist (#27, S1).
- **Streaming data:** pick one of StatefulDataLoader or MosaicML Streaming when a dataset
  is too large to copy. Until then, FSx stays the default.

None of these changes the entry criteria above. They are design notes for when S1–S3
start. The PRD still keeps all of this out of P0–P3.
