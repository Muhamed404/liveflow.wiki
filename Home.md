# Liveflow guide

Liveflow is **one screen for your whole delivery path**: what Jenkins is building, what ArgoCD will deploy, what is running in each environment, how it behaves, and the button that lets production change.

This guide is for **people who set it up and people who use it**. Read it in order the first time.

| # | Page | Read it when |
|---|---|---|
| 1 | [How Liveflow works](How-Liveflow-Works) | you want the idea in 5 minutes |
| 2 | [Install and run](Install-and-Run) | you are putting Liveflow on a server |
| 3 | [First setup, step by step](First-Setup) | Liveflow is running and empty |
| 4 | [Connect each tool](Connect-Each-Tool) | you need the exact token / permission for GitHub, Jenkins, ArgoCD, Kubernetes, Prometheus, Loki, Grafana |
| 5 | [Environments](Environments) | you fill in dev / staging / prod |
| 6 | [Using it every day](Daily-Use) | you deploy, release, roll back, or run a load test |
| 7 | [What your Jenkinsfiles must do](Jenkins-Contract) | you write the pipelines Liveflow triggers |
| 8 | [Troubleshooting](Troubleshooting) | a test is red or a station says “Unavailable” |
| 9 | [Full example: retail-store](Example-Retail-Store) | you want a complete, real configuration to copy |
| — | [API reference](API-Reference) | you build on the API |

Infrastructure checklist with every requirement in one place: [REQUIREMENTS.md](https://github.com/Muhamed404/liveflow/blob/main/REQUIREMENTS.md).
