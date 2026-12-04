### Hi, I'm Sanket Pokharel — Cloud Security & DevSecOps Engineer

I build zero-trust cloud infrastructure, hardened container/Kubernetes workloads, and automated shift-left CI/CD security gates.

- **Cloud & IaC Security:** AWS (VPC, IAM, KMS, CloudTrail), Terraform, Checkov (CIS AWS Benchmarks)
- **Container & K8s Hardening:** Docker (Non-Root / Read-Only RootFS), Kubernetes Pod Security Standards (`Restricted`), NetworkPolicies
- **Supply-Chain Security:** Trivy CVE Gates, Anchore Syft (CycloneDX SBOM), Sigstore Cosign (Keyless OIDC / Rekor)

#### Featured Proof-of-Work Repositories
| Project | Core Security Engineering | Verification Gate |
| :--- | :--- | :--- |
| **[k8s-supply-chain-hardening](https://github.com/sanket-cloudsec/k8s-supply-chain-hardening)** | K8s `Restricted` PSS, Default-Deny NetworkPolicy, CycloneDX SBOM & Keyless Cosign OIDC Signing | Checkov K8s + Sigstore `Verified OK` |
| **[aws-iam-vpc-hardening](https://github.com/sanket-cloudsec/aws-iam-vpc-hardening)** | Segmented AWS VPC, Chained SGs, IAM Escalation Guardrails & CMK-Encrypted Flow Logs | Checkov Terraform (`49/49` Passing) |
| **[cloud-sec-portfolio](https://github.com/sanket-cloudsec/cloud-sec-portfolio)** | Hardened Ubuntu EC2 Host & Non-Root Alpine Nginx Container (`UID 101`) | Trivy CI/CD Gate (`27 → 0` CVEs) |
