<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0ea5e9&height=200&section=header&text=Youssef%20Abidi&fontSize=48&fontColor=ffffff&fontAlignY=35&desc=Cloud%20%26%20DevOps%20Engineer&descAlignY=58&descSize=18" alt="Youssef Abidi — Cloud & DevOps Engineer" />
</p>

<p align="center">
  <a href="https://youssefabidi.me/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=800&color=38BDF8&center=true&vCenter=true&width=620&lines=Kubernetes+%E2%80%A2+GitOps+%E2%80%A2+Infrastructure+as+Code;CI%2FCD+pipelines+with+security+built+in;Self-healing+systems+on+Azure+%26+OpenStack;If+you+do+it+twice%2C+automate+it." alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://youssefabidi.me/"><img src="https://img.shields.io/badge/Portfolio-youssefabidi.me-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://linkedin.com/in/youssefabidi"><img src="https://img.shields.io/badge/LinkedIn-Youssef%20Abidi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:your@email.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## `$ whoami`

```yaml
name:        Youssef Abidi
role:        Cloud Engineering Student — ESPRIT (Engineering Cycle, Cloud track)
location:    Tunis, Tunisia 🇹🇳
focus:       [Kubernetes, GitOps, DevSecOps, IaC, Observability]
currently:   End-of-study internship (PFE) — Cloud & AI @ Next Step
languages:   [Arabic, French, English]
motto:       "Declarative, versioned, automated — or it didn't happen."
```

I design and automate cloud platforms: from provisioning infrastructure with **Terraform** and **Ansible**,
to shipping microservices through **Jenkins** and **ArgoCD**, to watching them with **Prometheus** and **Grafana**.
I care about pipelines that are reproducible, secure by default, and able to heal themselves.

---

## 🏗️ What I Build

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ GitOps & CI/CD
- Jenkins pipelines with Kaniko image builds
- ArgoCD ApplicationSets, two-repo GitOps pattern
- Kustomize overlays for `dev` / `staging` / `prod`

</td>
<td width="50%" valign="top">

### 🔐 DevSecOps
- Security gates: SonarQube, Trivy
- Secrets with Sealed Secrets
- Policy & runtime security: Kyverno, Falco

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ Cloud & IaC
- Self-managed Kubernetes on Azure & AKS
- Private cloud with OpenStack
- Terraform provisioning, Ansible configuration

</td>
<td width="50%" valign="top">

### 📈 Observability & Reliability
- Prometheus, Grafana, AlertManager
- Auto-remediation loops on Kubernetes
- Monitoring, alerting & outage reporting

</td>
</tr>
</table>

---

## 🔄 How I Ship Software

```mermaid
flowchart LR
    A[👨‍💻 git push] --> B[Jenkins CI]
    B --> C{Quality & Security<br/>SonarQube · Trivy}
    C -->|pass| D[Kaniko build]
    D --> E[(Docker Hub)]
    E --> F[GitOps repo<br/>Kustomize overlays]
    F --> G[ArgoCD]
    G --> H[☸️ Kubernetes<br/>AKS / Azure]
    H --> I[Prometheus · Grafana]
    I -->|alert| J[AlertManager]
    J -.->|auto-remediation| H
```

---

## 🚀 Featured Work

| Project | Description | Stack |
|---|---|---|
| **GitOps on Azure** · *Internship @ EXCELLIA Solutions* | GitOps deployment of a microservices application on a self-managed Kubernetes cluster on Azure | Kubernetes · ArgoCD · Azure · Jenkins |
| **DevSecOps Platform** | End-to-end GitOps pipeline with environment overlays, IaC provisioning and security gates, evolving toward a full DevSecOps posture | Jenkins · ArgoCD · Kustomize · Terraform · Trivy |
| **Self-Healing App** | Multi-tier application with a Prometheus → AlertManager → Kubernetes auto-remediation feedback loop | Prometheus · AlertManager · Kubernetes |
| [**NetPulse**](https://github.com/YoussefAbidi69/netpulse) | Internet connection monitor with auto-recovery, speed tests, phone alerts and outage reports | Docker · Linux · Python |
| **Project Management App** | Spring Boot + Angular app with dedicated Jenkins CI pipelines for backend and frontend | Spring Boot · Angular · Jenkins |

---

## 🧰 Tech Stack

**Cloud & Virtualization**
<p>
  <img src="https://skillicons.dev/icons?i=azure,aws,gcp&theme=dark" />
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=for-the-badge&logo=openstack&logoColor=white" height="48" />
</p>

**Containers, Orchestration & GitOps**
<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes&theme=dark" />
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" height="48" />
</p>

**CI/CD & Infrastructure as Code**
<p>
  <img src="https://skillicons.dev/icons?i=jenkins,githubactions,terraform,ansible&theme=dark" />
</p>

**Observability & Security**
<p>
  <img src="https://skillicons.dev/icons?i=prometheus,grafana&theme=dark" />
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=aqua&logoColor=white" height="48" />
</p>

**Languages & Frameworks**
<p>
  <img src="https://skillicons.dev/icons?i=python,bash,go,java,spring,angular,ts,js,c,cpp&theme=dark" />
</p>

**Databases & OS**
<p>
  <img src="https://skillicons.dev/icons?i=mysql,redis,linux,ubuntu&theme=dark" />
</p>

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=YoussefAbidi69&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&count_private=true" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=YoussefAbidi69&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&langs_count=8" height="165" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=YoussefAbidi69&theme=tokyonight&hide_border=true&background=0d1117" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=YoussefAbidi69&theme=tokyo-night&hide_border=true&bg_color=0d1117&area=true" width="95%" />
</p>

---

## 🎯 Currently

- 🔭 Working on my **end-of-study internship** in cloud computing & AI at **Next Step**
- 🌱 Exploring **AIOps** — bringing AI into Kubernetes operations and incident response
- 🛡️ Hardening my pipelines toward a full **DevSecOps** posture (policy-as-code, runtime security)
- 🤝 Open to collaborations on **cloud-native**, **platform engineering** and **automation** projects

---

<p align="center">
  <a href="https://youssefabidi.me/"><img src="https://img.shields.io/badge/Website-youssefabidi.me-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://linkedin.com/in/youssefabidi"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=YoussefAbidi69&label=Profile%20Views&color=0ea5e9&style=flat-square" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e3a8a,100:0f172a&height=100&section=footer" />
</p>
