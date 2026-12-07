<a href="https://youssefabidi.me/">
  <img src="./assets/header.svg" alt="Youssef Abidi — Cloud & DevOps Engineer" width="100%" />
</a>

<p align="center">
  <a href="https://youssefabidi.me/"><img src="https://img.shields.io/badge/youssefabidi.me-0d1117?style=for-the-badge&logo=googlechrome&logoColor=38bdf8" /></a>
  <a href="https://www.linkedin.com/in/youssef-abidi-/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" /></a>
  <a href="mailto:youssef.abidi@esprit.tn"><img src="https://img.shields.io/badge/youssef.abidi@esprit.tn-0d1117?style=for-the-badge&logo=maildotru&logoColor=D14836" /></a>
  <a href="https://hub.docker.com/u/youssefabidi1"><img src="https://img.shields.io/badge/Docker%20Hub-0d1117?style=for-the-badge&logo=docker&logoColor=2496ED" /></a>
</p>

<br/>

I'm a **Cloud Engineering student at ESPRIT** (Tunisia) who builds the platform side of software:
clusters that come up from git, pipelines that ship on every push, and monitoring that tells you before your users do.

```diff
+ Everything as code      →  Terraform · Ansible · Kustomize · Helm
+ Git as source of truth  →  Argo CD App-of-Apps, sync waves, self-heal & prune
+ No hand-built images    →  Kaniko in-cluster builds, no Docker-in-Docker
+ Observe, then automate  →  Prometheus · Grafana · Alertmanager
```

<br/>

## ◆ Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### ☁️ [E-commerce GitOps on Azure](https://github.com/YoussefAbidi69/gitops-ecommerce)
<sub>Internship · Excellia · 2026</sub>

8 Spring Boot microservices + Angular UI on a **self-managed kubeadm cluster on Azure**.
Argo CD runs an **App of Apps** with sync waves: `platform` → `data` → `app`.
GitLab CI builds each image, pushes to GHCR and bumps the tag with Kustomize.

`Argo CD` `Kustomize` `GitLab CI` `CloudNativePG` `PgBouncer` `Kafka · Strimzi` `MongoDB` `Traefik` `cert-manager`

</td>
<td width="50%" valign="top">

### ⚙️ [DevOps & GitOps CI/CD Platform](https://github.com/YoussefAbidi69/gitops-demo-app)
<sub>Personal project · 2026</sub>

A git push reaches the cluster with **zero manual steps**. Jenkins runs as a Kubernetes agent,
**Kaniko** builds without Docker-in-Docker, Argo CD syncs from a separate GitOps repo,
and Alertmanager emails when something breaks.

`Jenkins` `Kaniko` `Helm` `Argo CD` `Kind` `NGINX Ingress` `Prometheus` `Grafana` `Alertmanager`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏗️ [PI Cloud — TrustedWork](https://github.com/YoussefAbidi69/TrustedWork-Tunisia-)
<sub>Academic project · 2026</sub>

A private cloud we installed ourselves: **OpenStack IaaS** automated with Ansible,
Kubernetes on top, and TrustedWork — a freelancing platform of Spring Cloud microservices
(Eureka, API Gateway) with Angular front/back-offices and Python AI/ML services.

`OpenStack` `Ansible` `Kubernetes` `Docker Compose` `Spring Cloud` `Angular` `Flask`

</td>
<td width="50%" valign="top">

### 🪪 [Visitor Management System](https://github.com/YoussefAbidi69/ASE_stage)
<sub>Internship · ASE — Autonomous Systems Engineering · 2025</sub>

Badge-based check-in with **barcode & RFID readers**, a full visit history,
an admin dashboard and PDF/CSV report exports.

`Spring Boot` `Angular` `MySQL`

</td>
</tr>
</table>

<details>
<summary><b>How the Azure GitOps repo syncs</b> &nbsp;<sub>(click to expand)</sub></summary>
<br/>

```mermaid
flowchart LR
    dev([git push]) --> ci[GitLab CI<br/>build & push]
    ci --> reg[(GHCR)]
    ci -->|kustomize edit set image| repo[gitops-ecommerce]
    repo --> root{{Argo CD<br/>root app}}
    root --> p[platform · wave 0<br/>namespaces · storage · issuers]
    root --> d[data · wave 1<br/>CNPG · Kafka · MongoDB]
    root --> a[app · wave 2<br/>8 services · UI · ingress]
    p --> k8s[(kubeadm cluster<br/>on Azure)]
    d --> k8s
    a --> k8s
```

`platform` syncs without prune, so a namespace or StorageClass is never deleted by accident; `data` and `app` sync with prune + self-heal.
</details>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [worldcup-prediction-ml](https://github.com/YoussefAbidi69/worldcup-prediction-ml) | World Cup match predictor with ELO ratings and team form, plus an interactive dashboard | Python · Flask · scikit-learn · Chart.js |
| [Smart_Call_Center](https://github.com/YoussefAbidi69/Smart_Call_Center) | REST API for calls, agents and AI systems with OpenAPI docs | Spring Boot · JPA · MapStruct · MySQL |
| [GameMasterFX](https://github.com/YoussefAbidi69/GameMasterFX) | E-sports platform for tournaments, teams and players, web + desktop | JavaFX · Symfony · MySQL |
| [Integraation_QT](https://github.com/YoussefAbidi69/Integraation_QT) | Factory management app connected to an Arduino board | C++ · Qt · Arduino |
| [portfolio-app](https://github.com/YoussefAbidi69/portfolio-app) | My portfolio — data-driven, JSON content, i18n FR/EN/DE | Angular 18 |

</details>

<br/>

## ◆ Experience

| | Role | Company | Focus |
|:-:|---|---|---|
| **2026** | DevOps & Cloud Intern | Excellia | GitOps, Kubernetes on Azure, CI/CD, monitoring & alerting |
| **2025** | Web Development Intern | ASE — Autonomous Systems Engineering | Full-stack visitor management platform |
| **now** | Engineering Student, Cloud track | ESPRIT | Cloud, virtualization, storage, cloud security |

<br/>

## ◆ Toolbox

<table>
<tr><td><b>Cloud</b></td><td><img src="https://skillicons.dev/icons?i=azure,aws,gcp&theme=dark&perline=12" height="40" /> &nbsp; <img src="https://img.shields.io/badge/OpenStack-161b22?style=flat-square&logo=openstack&logoColor=ED1944" height="26" /></td></tr>
<tr><td><b>Containers & GitOps</b></td><td><img src="https://skillicons.dev/icons?i=docker,kubernetes&theme=dark" height="40" /> &nbsp; <img src="https://img.shields.io/badge/Argo%20CD-161b22?style=flat-square&logo=argo&logoColor=EF7B4D" height="26" /> <img src="https://img.shields.io/badge/Helm-161b22?style=flat-square&logo=helm&logoColor=white" height="26" /> <img src="https://img.shields.io/badge/Kustomize-161b22?style=flat-square&logo=kubernetes&logoColor=326CE5" height="26" /></td></tr>
<tr><td><b>CI/CD & IaC</b></td><td><img src="https://skillicons.dev/icons?i=jenkins,gitlab,githubactions,terraform,ansible&theme=dark" height="40" /> &nbsp; <img src="https://img.shields.io/badge/Kaniko-161b22?style=flat-square&logo=googlecloud&logoColor=F59E0B" height="26" /></td></tr>
<tr><td><b>Observability</b></td><td><img src="https://skillicons.dev/icons?i=prometheus,grafana&theme=dark" height="40" /> &nbsp; <img src="https://img.shields.io/badge/Alertmanager-161b22?style=flat-square&logo=prometheus&logoColor=E6522C" height="26" /></td></tr>
<tr><td><b>Data & Messaging</b></td><td><img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,kafka&theme=dark" height="40" /></td></tr>
<tr><td><b>Networking</b></td><td><img src="https://skillicons.dev/icons?i=nginx&theme=dark" height="40" /> &nbsp; <img src="https://img.shields.io/badge/Traefik-161b22?style=flat-square&logo=traefikproxy&logoColor=24A1C1" height="26" /> <img src="https://img.shields.io/badge/cert--manager-161b22?style=flat-square&logo=letsencrypt&logoColor=white" height="26" /></td></tr>
<tr><td><b>Code</b></td><td><img src="https://skillicons.dev/icons?i=python,bash,java,spring,angular,ts,js,go,cpp&theme=dark" height="40" /></td></tr>
<tr><td><b>OS</b></td><td><img src="https://skillicons.dev/icons?i=linux,ubuntu,git&theme=dark" height="40" /></td></tr>
</table>

<br/>

## ◆ On the Roadmap

<p>
  <img src="https://img.shields.io/badge/AZ--900-Azure%20Fundamentals-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-Cloud%20Practitioner-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/HashiCorp-Terraform%20Associate-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
</p>

<br/>

## ◆ GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=YoussefAbidi69&show_icons=true&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=38bdf8&text_color=c9d1d9&count_private=true&include_all_commits=true" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YoussefAbidi69&layout=compact&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=c9d1d9&langs_count=8" height="170" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=YoussefAbidi69&hide_border=true&background=0d1117&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8&sideLabels=c9d1d9&currStreakNum=f0f6fc&sideNums=f0f6fc&dates=8b949e&stroke=30363d" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=YoussefAbidi69&bg_color=0d1117&color=c9d1d9&line=38bdf8&point=f0f6fc&area=true&area_color=0ea5e9&hide_border=true" width="100%" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=YoussefAbidi69&label=profile%20views&color=0ea5e9&style=flat-square" />
</p>
