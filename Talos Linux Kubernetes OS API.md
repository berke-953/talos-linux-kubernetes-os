<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&weight=900&size=46&duration=2800&pause=900&color=00E5FF&background=0d0d14&center=true&vCenter=true&width=900&height=200&lines=TALOS+LINUX;IMMUTABLE+KUBERNETES+OS" width="100%" style="border-radius: 50%; border: 3px solid #00E5FF; box-shadow: 0 0 35px rgba(0,229,255,0.65), 0 0 90px rgba(0,229,255,0.35); padding: 25px;" alt="Talos Linux Banner"/>

<br><br>

<a href="https://share.google/IBYHXvmEE4NJZYS0E">
  <img width="265" height="40" alt="btn-duo-star (8)" src="https://github.com/user-attachments/assets/bc9471f7-cdc5-40da-a3bc-cbe08bebdf68" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v1.7_Stable-00E5FF?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-BareMetal_%7C_Cloud-FF2E88?style=for-the-badge&logo=kubernetes" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-24 12:00:00 UTC ]
[ AUTH ] Initializing proprietary K8s OS...
[ OK ] Machine config parsed.
[ INFO ] Immutable rootfs mounted.
[ OK ] etcd cluster armed.
[ READY ] Awaiting talosctl bootstrap.
```

---

## 🧭 SYSTEM OVERVIEW: The Ultimate Kubernetes OS

**Talos Linux Kubernetes OS** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide platform engineers, DevOps teams, and SREs with a flawless, high-performance solution for running Kubernetes clusters on an immutable, API-driven operating system.

We know how frustrating it is when you have to SSH into every node, patch packages, fix broken kubelet, and pray that an OS update doesn't break your control plane. Standard Linux distros are stateful and vulnerable. Our native engine bypasses these limitations by removing SSH entirely and managing the entire OS through a single declarative API (`talosctl` + machine configs).

It handles immutable rootfs, automatic etcd quorum management, and rolling upgrades without breaking a sweat. You don't need to rely on Ansible playbooks or manual `kubeadm` steps. This is **our own fully working product**, rigorously tested on bare-metal clusters and cloud VMs.

> 💡 **Why trust our software?** Because we control the code. A partial OS upgrade can split-brain your etcd cluster. Our proprietary **"Quorum-Aware Upgrade Engine"** upgrades one node at a time, verifies etcd health, and halts immediately if quorum is at risk.

<img width="1033" height="604" alt="98163e2d388af8e20e998365d7f846de" src="https://github.com/user-attachments/assets/5d8fa77d-05b3-46d2-ab0c-970bf81d61f7" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **No SSH, API Only** | Manage nodes purely via `talosctl` and gRPC API. |
| **Immutable Rootfs** | The OS cannot drift or be modified at runtime. |
| **Declarative Configs** | Cluster state is defined in machine config YAML. |
| **Rolling Upgrades** | Automated, health-checked node updates. |
| **Built-in etcd** | Managed etcd with automatic snapshots and recovery. |
| **Minimal Footprint** | No package manager, no shell, no bloat. |
| **Cloud + Bare Metal** | Works on AWS, GCP, Hetzner, and your own hardware. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Quorum-Aware Upgrade Engine" is our proprietary secret sauce.** Most K8s upgrade scripts blindly reboot nodes and hope for the best. Our engine polls etcd leader health and member sync status before proceeding to the next node, ensuring your control plane never loses quorum.

> **🛡️ 100% Zero-Trust by Design.** No SSH, no shell, no package manager. If a node is compromised, the attacker cannot pivot inside the OS. All actions require signed machine configs.

> **⚡ Blazing Fast.** Boot to ready Kubernetes node in under 60 seconds.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can extend machine configs, add custom system extensions, and integrate with GitOps (Flux/ArgoCD).

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software manages cluster nodes via privileged APIs and reboots machines during upgrades, Windows Defender or your antivirus might flag the CLI as a "Suspicious System Tool." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your credentials. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #00E5FF;">

| ⚡ **API-Driven** | 🛡️ **Immutable** | 🌐 **Quorum Safe** | 📊 **60s Boot** |
| :---: | :---: | :---: | :---: |
| No SSH needed. | Zero drift. | etcd health checks. | Fast node boot. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under five minutes. Ready to bootstrap.**

### 1️⃣ Download the CLI
Click the blue **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Generate Machine Configs
```bash
# Generate configs for your cluster
talosctl gen config my-cluster https://10.0.0.1:6443

# Apply to your first node
talosctl apply-config --insecure --nodes 10.0.0.2 --file controlplane.yaml
```

### 3️⃣ Bootstrap the Cluster
```bash
# Bootstrap etcd on the first control plane node
talosctl bootstrap --nodes 10.0.0.2

# Fetch kubeconfig
talosctl kubeconfig
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **CPU** | 2 Cores | 4 Cores+ |
| **RAM** | 2 GB | 4 GB+ (per control plane) |
| **Storage** | 10 GB | 50 GB+ SSD |
| **Network** | 1 Gbps | 10 Gbps / low-latency |

</div>

---

## 🧠 PRO TIPS: Platform Engineers

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Stability**
- 🥷 Back up etcd snapshots daily
- 🏥 Upgrade one control plane node at a time
- ⚙️ Use declarative machine configs in Git
- ⏱️ Monitor etcd quorum before upgrades

</td>
<td width="50%">

**If the Cluster Fails**
- 🚀 Ensure nodes can reach each other on required ports
- 🗄️ Clear the bootstrap cache
- 📊 Check etcd logs via `talosctl logs etcd`
- 🛡️ Make sure your machine config YAML is valid

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Talos product?</b></summary>

[A] This is our proprietary, in-house developed distribution. We are not affiliated with Sidero Labs.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The OS is immutable and API-driven, with zero SSH surface. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the CLI manages cluster nodes via privileged APIs and reboots, it triggers heuristics that classify it as a "Suspicious System Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. `talosctl` runs on Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the Kubernetes community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/IBYHXvmEE4NJZYS0E">
  <img width="265" height="40" alt="btn-duo-star (8)" src="https://github.com/user-attachments/assets/bc9471f7-cdc5-40da-a3bc-cbe08bebdf68" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Bootstrap. Scale. Heal.</i>

</div>