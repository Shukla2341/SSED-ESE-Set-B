# Runbook

Windows 11 requires WSL2 Ubuntu and Docker Desktop with Linux containers. For a new machine use elevated PowerShell `wsl --install -d Ubuntu`, restart if prompted, install Docker Desktop and enable Settings → Resources → WSL Integration → Ubuntu. In Ubuntu install missing packages with `sudo apt install curl jq openssl git python3 iproute2`. Install the Linux amd64 binaries from the [Minikube installer](https://minikube.sigs.k8s.io/docs/start/) and [kubectl installer](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) in /usr/local/bin. Keep shell scripts LF. Windows Node and Chrome are optional for screenshots.

After reboot start Docker Desktop and run in PowerShell

```powershell
cd C:\Users\Ashutosh\Downloads\SSED-ESE-Set-B
wsl.exe -d Ubuntu -- bash scripts/deploy.sh
# Alternative only where PowerShell scripts are allowed
.\Start-Deployment.ps1
```

Equivalent Ubuntu commands and diagnostics from the project root

```bash
bash scripts/deploy.sh
cat reports/ports
kubectl --context food-setb -n food-ordering get pods,deploy,svc,pvc,cm
scripts/generate-traffic.sh 30
scripts/verify.sh
cat reports/summary.txt
scripts/demo.sh
```

Use Grafana login admin. Copy its password privately from Ubuntu with the following command and clear the clipboard after use.

```bash
kubectl --context food-setb -n food-ordering get secret food-auth -o jsonpath='{.data.GF_SECURITY_ADMIN_PASSWORD}' | base64 -d | clip.exe
```

The verifier submits one normal order and one intentional null-items error to produce a 5xx sample. It saves the raw responses under reports. For a visual test click Place demo order and look for FOOD-. For screenshots use the README links and Prometheus /query in Table mode. To automate after verifying, run

```bash
source scripts/common.sh
for r in pods services pvc; do k get "$r" >reports/$r.txt; done
k get secret food-auth -o jsonpath='{.data.GF_SECURITY_ADMIN_PASSWORD}' | base64 -d | node.exe scripts/capture.mjs
node.exe scripts/capture.mjs public
```

After the exam run `scripts/stop-port-forward.sh` then `minikube stop -p food-setb` to retain the cluster. For optional workload removal run `scripts/cleanup.sh` while the cluster is running and type `REMOVE FOOD`. It keeps the namespace, PVC and Secret. Redeploy with the launcher.
