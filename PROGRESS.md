# Set B progress

## Inspection

Windows 11 x64 build 26300, i5-12500H, 15.7 GiB RAM, about 3 GiB available initially. Hypervisor present and WSL2 functioning. Ubuntu 26.04 sees 7.6 GiB. C drive had 27 GiB free before setup and roughly 25 GiB during deployment. No initial Docker containers or configured Kubernetes contexts. The old profiles referenced missing containers. No SetB-local package found.

Reused Docker Desktop 4.98, Engine 29.9.2, Compose 5.6.1, Minikube 1.39, kubectl 1.38, Helm 3.19, Git, OpenSSL, curl, jq, Node, npm and Chrome. Windows has Java and Maven. Ubuntu lacks native Java and its Maven path has invalid JAVA_HOME. Neither is required. GitHub CLI absent, public GitHub API used for fork and CI checks. No additional packages installed. Cached Grafana and Prometheus images reused. See local reports/windows.txt and linux.txt.

## Rubric

- [x] Q1 A — verified multi-stage Angular and Maven builds via CI, SHA publication and Docker pulls, JDBC environment variables.
- [x] Q1 B — namespace, three workloads, DNS, NodePort and internal Services, ConfigMap, generated Secret, Bound claim, resources and probes. Chrome and HTTP tests covered menu and ordering.
- [x] Q1 evidence — screenshots and local verification output. MySQL authentication checked independently of the demo.
- [x] Q2 A — Actuator, Micrometer, histogram, target UP, three raw five-minute queries with interpretation in README.
- [x] Q2 B — provisioned data source and four panels, exported dashboard and screenshot. No kube-state-metrics installed.
- [x] Q2 C — Grafana-managed P95 rule with 30s evaluation and 2m hold. Separate synthetic rule for demonstration.
- [x] Q2 D — query, dashboard, alert and target captures in screenshots.
- [ ] University roll number, approved push, mandatory upstream PR and Moodle submission.

## Verification record

Two runs passed all 30 checks. The second used the direct wsl.exe command from PowerShell. Windows policy blocks the optional PS1 file. The local reports directory contains the full inspection and logs. The reviewed evidence directory contains the submission subset. Query files 0 through 3 correspond to rate, P95, 5xx rate and up respectively. The negative test intentionally generated HTTP 500. The temporary simulation reached Pending in demo-2.json and Firing in demo-14.json. The final evaluation lists only the healthy real rule.
