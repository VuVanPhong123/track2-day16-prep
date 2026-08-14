# Day 16 readiness - Vũ Văn Phong - 2A202601647

## Cloud path

- Cloud provider: GCP
- Project: dedicated Day 16 project created
- Cloud identity: verified with Google Cloud CLI; sensitive identity information is redacted from submitted evidence
- Billing: enabled for the Day 16 project
- Free Trial / promotional credit: exhausted
- Budget alert: configured with email notifications
- Budget scope: Day 16 project only

## Local environment

- Python: 3.12.0 - PASS
- Git: 2.51.0.windows.2 - PASS
- GNU Make: 4.4.1 - PASS
- curl: 8.21.0 - PASS
- Docker: 28.5.1 - PASS
- Docker `hello-world`: PASS
- Python virtual environment: created and verified
- Local RAM: 15.67 GB
- Available disk space during readiness check: 37.58 GB

## Cloud CLI

- Google Cloud CLI: installed and verified
- Active account: verified
- Active project: verified as the Day 16 project
- Project billing: `billingEnabled: true`

## Terraform

- Terraform: 1.15.8
- Platform: windows_amd64
- `terraform apply`: NOT executed
- No infrastructure was created during readiness preparation

## Hugging Face and secrets

- Hugging Face account: ready
- Hugging Face Read token: created
- Token value: NOT included in this artefact
- `.env`: local only and ignored by Git
- `.venv`: ignored by Git
- No token or credential is included in Git or submitted screenshots

## GPU quota and fallback

- Intended region: asia-southeast1
- GPU quota: unavailable / not listed in GCP Quotas & System Limits
- `GPUS_ALL_REGIONS`: no quota available with the current project options
- GPU VM/Pod created during preparation: NO
- GPU quota increase requested during preparation: NO
- Fallback: CPU/manual path

## Cost and resource safety

- Budget alert: configured
- GPU VM created: NO
- Compute instance created: NO
- Disk created for this preparation: NO
- Static IP created: NO
- Model endpoint created: NO
- `terraform apply` executed: NO

## Readiness status

Day 16 preparation requirements are satisfied using GCP as the primary cloud path.

GPU quota is currently unavailable/not listed, so the planned fallback is the CPU/manual path as permitted by the Lab instructions.