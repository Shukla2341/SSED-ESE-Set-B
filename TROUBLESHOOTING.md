# Recovery in Ubuntu

Run `source scripts/common.sh` in a fresh shell to define k for the assignment context.

* The two legacy profiles had missing Docker containers. Leave them intact. Check `docker version` and `minikube status -p food-setb`. If the daemon is unavailable start Docker Desktop and verify Ubuntu integration.
* The initial PVC waited for the node and storage provisioner. Check `k describe pvc mysql` and `k get events --sort-by=.lastTimestamp`. It bound automatically once Ready.
* Docker Hub returned HTTP 429 to containerd. Docker Desktop pulled mysql:8.4 successfully. Loading with `minikube -p food-setb image load mysql:8.4` and restarting the waiting MySQL rollout resolved the backoff. The launcher now loads cached images first.
* For startup failures run `k describe pod POD`, `k logs POD --previous`, `k get endpointslices`. Check service selectors, OOMKilled, probes and JDBC DNS. Restore the original Secret if missing for a populated claim. Changing environment passwords does not change existing MySQL grants.
* After replacing Pods, rerun scripts/start-port-forward.sh and read reports/ports. Check reports for forwarding errors. Browser access requires WSL localhost forwarding.
* For missing metrics check /actuator/prometheus for buckets, verify the Prometheus targets page, generate traffic and wait two scrape intervals. Inspect `k logs deploy/grafana` for provisioning errors. After changing mounted files apply via deployment and restart the affected monitoring Deployment to reread startup configuration. This discards its ephemeral history.

Windows blocked Start-Deployment.ps1 under its script execution policy. Use the direct wsl.exe command in COMMANDS.md. No policy change is needed.
