# DevOps Roadmap: Zero to Job-Ready in 6 Months

A free, practical plan to become a DevOps engineer. Every month has **what to learn**, **one project to build**, and a **"you're ready when…"** check, so you always know when to move on.

Made by **DevOps with Anisha**: [YouTube](https://www.youtube.com/@LearnDevOpsWithAnisha) · [Instagram](https://www.instagram.com/learndevopswithanisha)

⭐ Star this repo to save it, and tick the boxes as you go.

---

## The plan at a glance

| Month | Focus | Project |
|---|---|---|
| 1 | Linux & networking | Server health-check script on cron |
| 2 | Git & Python | Python monitor that alerts Slack/Discord |
| 3 | Docker & CI/CD | Containerised app with a GitHub Actions pipeline |
| 4 | AWS & Terraform | Network + load balancer + servers, all from code |
| 5 | Kubernetes | Helm + autoscaling + Argo CD deployments |
| 6 | Monitoring, security, job prep | Capstone: push → test → scan → deploy → monitor |

**Time:** about 10–12 hours a week. If a month takes six weeks, that's fine. Just don't skip the basics.

---

## Month 1: Linux & networking

Almost every server you'll touch runs Linux. This is your foundation.

**Learn**
- [ ] Command line: files, permissions, users, processes
- [ ] Reading logs when something breaks (`journalctl`, `/var/log`)
- [ ] Text tools: `grep`, `sed`, `awk`
- [ ] Networking: IP addresses, ports, DNS, HTTP
- [ ] SSH and key-based login
- [ ] Bash scripting

**Project:** a script that checks disk space, memory and a list of websites, and runs every 10 minutes with `cron`.

**You're ready when** you can SSH into a server, find out why a service won't start, and automate the fix.

---

## Month 2: Git & Python

**Learn**
- [ ] Git: commits, branches, merging, resolving conflicts
- [ ] Pull requests and code review on GitHub
- [ ] Python for automation: files, APIs, running commands
- [ ] YAML (you'll write it every day from next month)

**Project:** rebuild your Month 1 script in Python and make it send an alert to Slack or Discord when something fails.

**You're ready when** you can work on a shared repo without fear and write a script that talks to an API.

---

## Month 3: Docker & CI/CD

**Learn**
- [ ] Docker: images, containers, Dockerfiles
- [ ] Small images with multi-stage builds
- [ ] Docker Compose (app + database locally)
- [ ] CI/CD concepts: build, test, package on every push
- [ ] GitHub Actions (one CI tool learned well is enough)

**Project:** containerise a web app and add a pipeline that tests it and pushes the image on every merge.

**You're ready when** a push to GitHub gives you a tested Docker image without you touching anything.

---

## Month 4: AWS & Terraform

**Learn**
- [ ] One cloud well. AWS has the most jobs: IAM, EC2, VPC, S3
- [ ] ⚠️ Set a billing alarm on day one, and delete what you build
- [ ] Terraform: create infrastructure from code
- [ ] A little Ansible for configuring servers

**Project:** use Terraform to build a network, a load balancer and servers running your app. Then destroy it all.

**You're ready when** you can rebuild your entire environment with a single command.

---

## Month 5: Kubernetes

**Learn**
- [ ] Core objects: pods, deployments, services, ingress
- [ ] Operating it: rolling updates, rollbacks, health checks, autoscaling
- [ ] Helm charts
- [ ] GitOps with Argo CD
- [ ] Practise locally with `kind` or `minikube` to avoid cloud bills

**Project:** deploy your app with Helm, expose it, autoscale it, and let Argo CD deploy every change.

**You're ready when** you can find out why a pod is crashing, and fix it.

---

## Month 6: Monitor, secure, get hired

**Learn**
- [ ] Metrics with Prometheus, dashboards in Grafana, alerts
- [ ] Security basics: scan images, never commit secrets, least-privilege access
- [ ] Job prep: project-based resume, active LinkedIn, explaining your capstone

**Capstone:** one push to GitHub tests, scans and deploys your app to Kubernetes, with Grafana watching it.

That one project proves more than any certificate.

---

## Weekly routine

| When | What |
|---|---|
| Mon–Fri | 1 hour learning the topic |
| Saturday | 3–4 hours building the project |
| Sunday | 1–2 hours reviewing, and posting what you learned on LinkedIn |

## Avoid these 4 mistakes

1. Watching tutorials for weeks without building anything.
2. Jumping to Kubernetes before you understand Linux and Docker.
3. Collecting certificates with no projects to show.
4. Leaving cloud resources running and getting a surprise bill.

---

## Watch the videos

- [MCP vs API Explained in 2 Minutes](https://youtu.be/i5hSxp8MHLw)
- More videos on every topic in this roadmap: [@LearnDevOpsWithAnisha](https://www.youtube.com/@LearnDevOpsWithAnisha)

Found this useful? ⭐ Star the repo and share it with a friend who's starting DevOps.
