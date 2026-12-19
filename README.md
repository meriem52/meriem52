<a href="https://meriem52.github.io/Mariem_logtari/"><img src="assets/banner.svg" alt="Mariem Logtari: DevOps, Cloud, MLOps and AIOps engineering student" width="100%"></a>

<p align="center">I build cloud-native platforms end to end (Terraform, Kubernetes, GitOps, CI/CD) and put ML and LLM systems into production with the same rigor: containers, supply-chain security, observability, evaluation and human-approved automation.</p>

<p align="center">
  <a href="https://meriem52.github.io/Mariem_logtari/"><img src="assets/button.svg" alt="View my portfolio" height="56"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mariem-logtari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mariem.logtari.pro@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<img src="assets/figures.svg" alt="~50 tok/s LLM served with vLLM; −30% estimated GPU hosting cost; 35+ ShopFlow increments; 13/13 TerraPilot eval cases" width="100%">

### 🚀 Featured projects

<p align="center">
  <a href="https://github.com/meriem52/cloud-native-platform"><img src="assets/card-cloud.svg" alt="ShopFlow: cloud-native platform" width="32%"></a>
  <a href="https://github.com/meriem52/terrapilot"><img src="assets/card-aiops.svg" alt="TerraPilot: agentic IaC" width="32%"></a>
  <a href="https://github.com/meriem52/multimodal-short-formats-generation"><img src="assets/card-mlops.svg" alt="Multimodal shorts: MLOps deployment" width="32%"></a>
</p>

### 💼 Experience

| When | Role | Highlights |
| --- | --- | --- |
| Jun–Aug 2026 | **Cloud/DevOps & AI intern** · Acteek, Tunis | Modular Terraform on OVHcloud to serve LLMs with vLLM (8B model on L40S, ~50 tokens/s, first token under 400 ms); GPU matching engine ranking 20+ configurations (up to 30% estimated savings); 5-tool MCP server querying 30+ Prometheus/Grafana metrics (p95 under 2 s) |
| Jun–Aug 2025 | **DevOps intern** · Hydatis, Tunis | Keycloak SSO federated with LDAP for 3 apps (50 accounts, 6 RBAC roles); GitLab CI/CD and Jenkins pipelines for 4 containerized apps; dev and staging environments with Terraform and Docker Compose |
| Jun–Aug 2024 | **AI & DevOps intern** · CIMF, Tunis | AI fraud detection: model detecting fraudulent transactions, containerized and integrated into a CI/CD pipeline |
| 2022–2027 | **Engineering degree** · INSAT, Tunis | Networks & Telecommunications, Cybersecurity track; member of Securinets, ACM and IEEE |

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

### 📂 More projects

- [PaperLens](https://github.com/meriem52/Chatbot_RAG): RAG over 3GPP specs with hybrid retrieval (BM25 + Qdrant, RRF, cross-encoder reranking), verified citations and a Hit@K / MRR evaluation harness.
- [detection-as-code-soc](https://github.com/meriem52/detection-as-code-soc): Sigma rules mapped to MITRE ATT&CK, tested in CI and measured with Atomic Red Team.
- [mini-mssp-soc](https://github.com/meriem52/mini-mssp-soc): multi-tenant SOC pipeline on Wazuh with per-client SLAs and MTTD/MTTR KPIs.
- [handwritten-feedback-ai](https://github.com/meriem52/handwritten-feedback-ai): Gemini Vision pipeline that transcribes handwritten forms and classifies expectations, single-document and batch.
- [sitesense](https://github.com/meriem52/sitesense): IoT-style building energy monitoring, Node.js + PostgreSQL API and an Expo app with a Three.js 3D room view, tested in CI.
- [Distributed anomaly detection](https://github.com/meriem52/D-tection-Distribu-e-d-Anomalies-de-Consommation-CPU-et-Bande-Passante): mobile JADE agents and Python monitors detecting CPU and bandwidth anomalies, in Docker.


### 🤝 Open source contributions

| Project | Contribution | Status |
| --- | --- | --- |
| [hashicorp/terraform-provider-aws](https://github.com/hashicorp/terraform-provider-aws) | [#51831](https://github.com/hashicorp/terraform-provider-aws/pull/51831) · docs: clarify `enable_dns_support` and `enable_dns_hostnames` on `aws_vpc` (fixes confusion reported in [#28058](https://github.com/hashicorp/terraform-provider-aws/issues/28058)) | 🟡 In review |
| [external-secrets/external-secrets](https://github.com/external-secrets/external-secrets) | [#7442](https://github.com/external-secrets/external-secrets/pull/7442) · fix(oracle): return `NoSecretErr` when a secret is not found, so `deletionPolicy` is applied correctly (Go) | 🟡 In review |
