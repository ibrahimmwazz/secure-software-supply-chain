# Secure Software Supply Chain (SLSA Level 3)

This project demonstrates an enterprise-grade solution to the software supply chain crisis (e.g., the SolarWinds hack). It proves how to cryptographically sign Docker images during the CI/CD build process and enforce signature verification at runtime using Kubernetes admission controllers.

## 🛡️ The Problem
Attackers often compromise registries or CI/CD pipelines to replace legitimate container images with malicious ones (containing backdoors or crypto-miners). If Kubernetes blindly pulls and runs `my-app:latest`, it will execute the malware.

## 🏗️ The DevSecOps Solution
This architecture guarantees **Image Integrity** and **Non-Repudiation** using Sigstore (Cosign) and Kyverno.

1. **Keyless Signing (Cosign)**: The GitHub Actions pipeline builds the Docker image and uses `cosign` to sign it. Instead of managing complex private keys, it uses OIDC (OpenID Connect) to cryptographically bind the signature to the specific GitHub Actions workflow identity.
2. **Admission Control (Kyverno)**: A Kubernetes cluster is configured with Kyverno. Before any Pod is allowed to start, Kyverno intercepts the request, looks up the image in the registry, and verifies the Cosign signature.
3. **Enforcement**: If the image was altered or built by an unauthorized source, Kyverno blocks the deployment entirely.

## 📁 Project Structure
- `.github/workflows/slsa-pipeline.yml`: The CI/CD pipeline that builds, pushes to GitHub Container Registry (GHCR), and signs the image.
- `Dockerfile`: A mock application environment.
- `k8s/verify-image-signature.yaml`: The Kyverno ClusterPolicy that enforces the cryptographic check at the Kubernetes API level.

## 🚀 How to Run
1. Commit code to the `main` branch.
2. GitHub Actions will build the image and push it to GHCR.
3. It will generate a cryptographic attestation mapping the image digest to the GitHub Action run.
4. Deploy Kyverno to your cluster (`helm install kyverno kyverno/kyverno -n kyverno --create-namespace`).
5. Apply the policy: `kubectl apply -f k8s/verify-image-signature.yaml`.
6. Attempt to deploy an unsigned image—Kubernetes will throw an `AdmissionWebhookDenied` error.

## 📝 Author
Demonstration of advanced DevSecOps Supply Chain Security.
