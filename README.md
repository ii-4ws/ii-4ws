# Aws Raed Diab

**Backend Engineer | Real-Time Systems | Cybersecurity**

---

I build security-focused backend systems — real-time detection pipelines, encrypted storage layers, and OS-level monitoring tools. My work sits at the intersection of distributed systems engineering and offensive security research.

Currently designing multi-modal AI pipelines that operate under real-time constraints (sub-second latency, lossy video, live decision-making) and building security tooling that interfaces directly with kernel-level APIs rather than wrapping high-level libraries.

---

### Featured Projects

**[RealSync](https://github.com/ii-4ws/RealSync)** — Real-time deepfake detection for live video meetings

Multi-modal AI pipeline (7 models, ~3.2 GB) that monitors Zoom, Google Meet, and Microsoft Teams calls for face swaps, voice cloning, and social engineering. SPRT-based verdict engine converges to detection in 2–3 frames. 3-tier architecture: React/TypeScript dashboard, Node.js/Express backend, FastAPI inference service on GPU.

`TypeScript` `Node.js` `FastAPI` `PyTorch` `WebSocket` `PostgreSQL` `Docker`

---

**[TrustAI](https://github.com/ii-4ws/TrustAI)** — Privacy-first invoice processing agent

Multi-agent pipeline (extraction → validation → reflection) running Llama 3 via Ollama with Tesseract OCR. 100% local processing — zero external API calls. Built for UAE VAT compliance with automated TRN detection and direct Excel output.

`FastAPI` `React` `Ollama/Llama 3` `Tesseract OCR` `OpenCV`

---

**[keyscope](https://github.com/ii-4ws/keyscope)** — Cross-platform keystroke monitoring framework

OS-native capture via Linux evdev (`/dev/input`) and Windows `SetWindowsHookExW` (ctypes) — bypasses EDR-flagged pip libraries. AES-256-GCM encrypted storage with PBKDF2 key derivation (480K iterations). Window-title correlation, clipboard monitoring, 63 tests.

`Python` `evdev` `ctypes` `cryptography` `GitHub Actions CI`

---

**[pwscore](https://github.com/ii-4ws/pwscore)** — Breach-aware password strength analyzer

7 analysis methods (Markov-3, zxcvbn, bloom filter, HIBP k-anonymity, Shannon entropy, pattern detection) achieving 0.0% false-strong rate versus 60% for naive entropy. Containerized with non-root Docker, rate-limited FastAPI service, Prometheus metrics.

`Python` `FastAPI` `Docker` `cryptography` `Prometheus`

---

### Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Backend & Infrastructure**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat&logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

**Security & Networking**<br>
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat&logo=metasploit&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat)
![OpenVAS](https://img.shields.io/badge/OpenVAS-66A811?style=flat)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat&logo=burpsuite&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=flat&logo=owasp&logoColor=white)
![AES-256-GCM](https://img.shields.io/badge/AES--256--GCM-333333?style=flat)
![SSL/TLS](https://img.shields.io/badge/SSL%2FTLS-333333?style=flat)
![IPSec](https://img.shields.io/badge/IPSec-333333?style=flat)
![IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-333333?style=flat)

**AI / ML**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat)

**DevOps & Tools**<br>
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat&logo=oracle&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

### Currently

- Building real-time detection systems that operate under degraded-quality video (360p, H.264 compression, packet loss)
- Developing OS-level security tooling using kernel APIs (`evdev`, `SetWindowsHookExW`) instead of library wrappers
- Designing encrypted storage pipelines with per-file key derivation and rotation

---

### Contact

**Email:** awsrauniversity@gmail.com<br>
**GitHub:** [github.com/ii-4ws](https://github.com/ii-4ws)
