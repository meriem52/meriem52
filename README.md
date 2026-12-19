<h1 align="center">Hi, I'm Mariem 👋</h1>
<p align="center"><b>DevOps · Cloud · MLOps · AIOps</b> engineering student at INSAT</p>
<p align="center">I build cloud-native platforms end to end (Terraform, Kubernetes, GitOps, CI/CD) and put ML and LLM systems into production with the same rigor: containers, supply-chain security, observability, evaluation and human-approved automation.</p>

<p align="center">
  <a href="https://meriem52.github.io/Mariem_logtari/"><img src="https://img.shields.io/badge/Portfolio-2557D6?style=flat&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/mariem-logtari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mariem.logtari.pro@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

🎯 Looking for a **4 to 6 month end-of-studies internship (PFE)** in DevOps, Cloud, SRE or MLOps from **February 2027**.

---

### 🛠️ What I build with

| Area | Tools |
| --- | --- |
| **Cloud & IaC** | AWS (VPC, EKS, RDS, IAM, KMS), Terraform (modules, `terraform test`, tflint, Checkov, Infracost) |
| **Containers & Kubernetes** | Docker (multi-stage, distroless, multi-arch), Kubernetes, Helm, Kustomize, kind, Karpenter, Gateway API |
| **CI/CD & GitOps** | GitHub Actions (reusable workflows, OIDC), Jenkins (JCasC, shared libraries), Argo CD (app-of-apps, ApplicationSets) |
| **Supply chain & security** | Trivy, Cosign, SBOM / SLSA provenance, OPA/Rego, Sigma, Wazuh, Elastic |
| **Observability** | Prometheus, Grafana |
| **MLOps & AIOps** | LangGraph agents, MCP servers, RAG (Qdrant, BM25, rerankers), LLM evaluation harnesses, Gemini Vision |
| **Languages** | Go, Python, Bash, TypeScript, Java |

### 🚀 Featured projects

**[ShopFlow: cloud-native platform](https://github.com/meriem52/cloud-native-platform)** · *Cloud / DevOps*
Go and FastAPI microservices (NATS JetStream, transactional outbox, PostgreSQL) shipped the production way: Terraform modules for a multi-AZ VPC, EKS with Karpenter and RDS, CI with OIDC to AWS, Helm charts validated by kubeconform and helm-unittest, and GitOps delivery with Argo CD ApplicationSets and automated image promotion. Built in 35+ documented increments ([roadmap](https://github.com/meriem52/cloud-native-platform/blob/main/ROADMAP.md)).

**[TerraPilot: agentic Infrastructure as Code](https://github.com/meriem52/terrapilot)** · *AIOps / Platform engineering*
Describe infrastructure in plain words and a LangGraph agent writes the Terraform, runs fmt/validate/plan, tflint, Checkov and policy-as-code (Python + Rego), fixes its own errors, and stops for a human. Applies are bound to a SHA-256 of the approved plan, every action is audit-logged, and the tools are exposed as an MCP server. Tracked with an eval suite (13/13 valid after self-correction).

**[Multimodal shorts generation: MLOps deployment](https://github.com/meriem52/multimodal-short-formats-generation)** · *MLOps*
I own the deployment layer of a team ML project that turns long videos into shorts: hardened Docker image, Helm chart with HPA/PDB, Argo CD + Terraform on kind, multi-arch release to GHCR with SBOM, SLSA provenance, Trivy and keyless Cosign signing, and Prometheus/Grafana metrics.

**[PaperLens: RAG over 3GPP specs](https://github.com/meriem52/Chatbot_RAG)** · *LLM / MLOps*
Hybrid retrieval (BM25 + Qdrant, RRF fusion, cross-encoder reranking) with verified citations, and an evaluation harness measuring Hit@K, Precision@K and MRR so retrieval changes are judged on numbers.

**[Detection-as-Code SOC](https://github.com/meriem52/detection-as-code-soc)** · *SecOps*
Sigma rules for Windows and AWS CloudTrail mapped to MITRE ATT&CK, gated by pytest in CI, converted to Elastic queries and measured with Atomic Red Team purple-team runs.

<details>
<summary><b>More projects</b></summary>

- [mini-mssp-soc](https://github.com/meriem52/mini-mssp-soc): multi-tenant SOC pipeline on Wazuh with per-client SLAs and MTTD/MTTR KPIs.
- [handwritten-feedback-ai](https://github.com/meriem52/handwritten-feedback-ai): Gemini Vision pipeline that transcribes handwritten forms and classifies expectations, single-document and batch.
- [sitesense](https://github.com/meriem52/sitesense): IoT-style building energy monitoring, Node.js + PostgreSQL API and an Expo app with a Three.js 3D room view, tested in CI.
- [Distributed anomaly detection](https://github.com/meriem52/D-tection-Distribu-e-d-Anomalies-de-Consommation-CPU-et-Bande-Passante): mobile JADE agents and Python monitors detecting CPU and bandwidth anomalies, in Docker.

</details>

### 🤝 Open source contributions

| Project | Contribution | Status |
| --- | --- | --- |
| [hashicorp/terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws) | [#51831](https://github.com/hashicorp/terraform-provider-aws/pull/51831) · docs: clarify `enable_dns_support` and `enable_dns_hostnames` on `aws_vpc` (fixes confusion reported in [#28058](https://github.com/hashicorp/terraform-provider-aws/issues/28058)) | 🟡 In review |
| [external-secrets/external-secrets](https://github.com/external-secrets/external-secrets) | [#7442](https://github.com/external-secrets/external-secrets/pull/7442) · fix(oracle): return `NoSecretErr` when a secret is not found, so `deletionPolicy` is applied correctly (Go) | 🟡 In review |
