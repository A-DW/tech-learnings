# 🧠 Tech Learnings

A living, ever-evolving knowledge base documenting what I learn along the way — AI, tools, infrastructure, automation, cybersecurity, and everything in between.

> This repo is not a course. It's a map of my technical journey.

---

## 📂 Structure

```
tech-learnings/
├── ai/                  # LLMs, prompting, local inference, APIs
├── tools/               # CLI tools, dev utilities, platforms
├── infrastructure/      # Docker, Linux, Cloudflare, cloud
├── automation/          # N8N, scripting, workflow design
├── cybersecurity/       # Techniques, CTFs, research notes
├── networking/          # Protocols, proxies, tunnels
└── resources/           # Curated links, references, cheatsheets
```

---

## 🗂️ Topics

### 🤖 AI
- [ ] Local LLM deployment with Ollama
- [ ] LLM API integration and cost optimization
- [ ] Prompt engineering patterns
- [ ] AI workflow automation (N8N + LLMs)

### 🛠️ Tools
- [ ] VS Code setup & extensions
- [ ] Docker & container orchestration
- [ ] Git advanced workflows
- [x] [Antigravity IDE — Linux tarball install, sandbox troubleshooting & GNOME launcher](tools/antigravity-ide/Antigravity-IDE-Manual.md)
- [x] [Agnostic Local DevContainer — language-agnostic Docker Compose dev environment, volumes & troubleshooting](tools/agnostic-local-devcontainer/Agnostic-Local-DevContainer-Manual.md)

### 🏗️ Infrastructure
- [x] [Linux VMs with QEMU/KVM — libvirt, virt-manager, desktop & headless server setup](infrastructure/qemu-kvm/Linux-VMs-with-QEMU-KVM-Manual.md)
- [x] [LAMP Offline on Ubuntu Server — USB-based .deb installs, Apache/PHP/MySQL wiring & phpMyAdmin](infrastructure/lamp-offline-school-project/LAMP-Offline-on-Ubuntu-Server-Manual.md)
- [ ] Ubuntu 24.04 server hardening
- [ ] Cloudflare tunnels & DNS
- [ ] Oracle Cloud & self-hosting

### ⚙️ Automation
- [ ] N8N workflows
- [ ] Python automation scripts
- [ ] Google Cloud APIs (Sheets, Places)
- [x] [N8N on Raspberry Pi 5 — pinned Docker Compose, Tailscale HTTPS & Cloudflare Tunnel webhooks](automation/n8n-rpi5-selfhosted/N8N-RPi5-Self-Hosted-Manual.md)

### 🔐 Cybersecurity
- [ ] Privilege escalation techniques
- [ ] Network analysis
- [ ] CTF write-ups

---

## 📅 Log

| Date | Topic | Notes |
|------|-------|-------|
| 2026-12-02 | LAMP Offline on Ubuntu Server | Offline `.deb` installs from a USB drive in dependency order, Apache `ServerName`/`DirectoryIndex`/virtual-host setup, PHP and phpMyAdmin wired into Apache, MySQL users and group permissions |
| 2026-12-01 | N8N on Raspberry Pi 5 | Pinned n8n image with SQLite, n8n-served Tailscale HTTPS certificates, Cloudflare Tunnel limited to OAuth callback and webhook paths, backup/update/cert-renewal scripts |
| 2026-10-10 | Agnostic Local DevContainer | Compose-based Dev Container template, named volumes for `node_modules`/npm cache, root-to-`node` ownership fix, full-reset workflow |
| 2026-10-10 | Linux VMs with QEMU/KVM | KVM/QEMU/libvirt/virt-manager stack, NAT-first VirtIO VM, headless Ubuntu Server managed over `qemu+ssh` |
| 2026-06-10 | Antigravity IDE on Linux | User-local tarball install, `--no-sandbox` fix, GNOME `.desktop` launcher wiring |

---

## 📌 Notes

- Notes are raw and opinionated — written for future me, not for documentation's sake.
- Each folder may contain its own `README.md` with deeper context.
