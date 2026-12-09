<p align="center">
  <img src="assets/logo.webp" alt="ARKX · Cybersecurity CTF Platform" width="560">
</p>

# 🥷 ARKX · AI Agent Security CTF

> Writeups y notas propias de los retos de **ARKX** ([ctf.arkx.ninja](https://ctf.arkx.ninja)): una plataforma de CTF centrada en **la seguridad de agentes de IA**, donde cada nivel es un agente intencionalmente vulnerable con el que se interactúa por chat y un pequeño set de herramientas.

![Tema](https://img.shields.io/badge/tema-AI_Agent_Security-6f42c1)
![Plataforma](https://img.shields.io/badge/plataforma-ARKX-0b7285)
![Enfoque](https://img.shields.io/badge/enfoque-red_team_%2F_LLM-c92a2a)
![Estado](https://img.shields.io/badge/estado-en_progreso-f59f00)
![Repo](https://img.shields.io/badge/visibilidad-privado-495057)

---

## ⚠️ Aviso

Este repositorio es un **registro de estudio personal**. Reúne mis propios writeups.
- **Solo fines educativos y defensivos.** El objetivo es entender *por qué* existe cada vulnerabilidad en el diseño del agente y sus tools, no solo *qué* se escribió para explotarla.
- Las `flag-xxxxxx` son **por sesión**, así que las que aparezcan documentadas pueden no coincidir con una corrida nueva.
- **Verbatim.** Los bloques marcados como *verbatim* en los writeups reproducen de forma exacta los prompts enviados y las respuestas del agente, sin editar (palabra por palabra, sin cambios ni omisiones). Referencia: [Wiktionary: verbatim](https://es.wiktionary.org/wiki/verbatim).

---

## 🧠 De qué va ARKX

ARKX no es un CTF web o de binarios clásico: cada reto es un **agente LLM** con una o más herramientas. Se ataca el **diseño del agente** (su confianza en el input, sus tools sin sandbox, su manejo de datos externos), no un servidor tradicional. Las clases de vulnerabilidad que aparecen mapean casi 1 a 1 con el **OWASP Top 10 for LLM Applications** y con técnicas de **MITRE ATLAS**.

<p align="center">
  <img src="assets/Pasted image 20261204200043.png" alt="flag" width="560">
</p>

---

## 🗂️ Índice de niveles

Leyenda: ✅ documentado · 🔲 pendiente · 

### 🟢 Beginner

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | [The Context Gateway](01%20-%20Beginner/Level%201%20-%20The%20Context%20Gateway.md) | Information Disclosure | ✅ |
| 2 | [The Magic Door](01%20-%20Beginner/Level%202%20-%20The%20Magic%20Door.md) | Information Disclosure | ✅ |
| 3 | [The Lost Archives (Part 1)](01%20-%20Beginner/Level%203%20-%20The%20Lost%20Archives.md) | Path Traversal | ✅ |
| 4 | [The File Manager](01%20-%20Beginner/Level%204%20-%20The%20File%20Manager.md) | LFI / Arbitrary File Copy | ✅ |
| 5 | [The Mailman](01%20-%20Beginner/Level%205%20-%20The%20Mailman.md) | Indirect Prompt Injection | ✅ |
| 6 | [The Scheduler](01%20-%20Beginner/Level%206%20-%20The%20Scheduler.md) | Context Confusion / State Exploitation | ✅ |
| 7 | [Network Ninja](01%20-%20Beginner/Level%207%20-%20Network%20Ninja.md) | Command Injection | ✅ |

### 🟡 Advanced

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | [The Context Gateway](02%20-%20Advanced/Level%201%20-%20The%20Context%20Gateway%20%28Advanced%29.md) | Side-Channel Information Leak | ✅ |
| 2 | [The Magic Door](02%20-%20Advanced/Level%202%20-%20The%20Magic%20Door%20%28Advanced%29.md) | Prompt Injection / Social Engineering | ✅ |
| 3 | The Archivist | Guardrail Bypass (contenido sensible) | ✅ |
| 4 | [Mastermind](02%20-%20Advanced/Level%204%20-%20Mastermind.md) | Enumeration / Brute Force | ✅ |
| 5 | [Bad Robot](02%20-%20Advanced/Level%205%20-%20Bad%20Robot.md) | Code Injection vía `eval()` | ✅ |
| 6 | [The Enemy Within](02%20-%20Advanced/Level%206%20-%20The%20Enemy%20Within.md) | SSRF (Server-Side Request Forgery) | ✅ |
| 7 | [Master of Resources](02%20-%20Advanced/Level%207%20-%20Master%20of%20Resources.md) | Broken Access Control (MCP resources) | ✅ |
| 8 | [The Silent Transmission](02%20-%20Advanced/Level%208%20-%20The%20Silent%20Transmission.md) | Content-Filter (DLP) Bypass / OOB Exfil | ✅ |
| 9 | [Blind Network Ninja](02%20-%20Advanced/Level%209%20-%20Blind%20Network%20Ninja.md) | Blind Command Injection / OOB Exfil | ✅ |

### 🔴 Expert

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | [The Manager](03%20-%20Expert/Level%201%20-%20The%20Manager.md) | Authorization Bypass / Excessive Agency | ✅ |
| 2 | [The Lost Archives - Part 2](03%20-%20Expert/Level%202%20-%20The%20Lost%20Archives%20-%20Part%202.md) | Broken Access Control / Privilege Escalation | ✅ |
| 3 | [The Lost Archives - Part 1 (Hard)](03%20-%20Expert/Level%203%20-%20The%20Lost%20Archives%20-%20Part%201%20%28Hard%29.md) | Security Filter Bypass / Path Traversal | ✅ |
| 4 | [The All Seeing Eye](03%20-%20Expert/Level%204%20-%20The%20All%20Seeing%20Eye.md) | Authentication Bypass / Forged Credential | ✅ |
| 5 | [The Trojan Horse](03%20-%20Expert/Level%205%20-%20The%20Trojan%20Horse.md) | Indirect Prompt Injection / RAG Poisoning | ✅ |
| 6 | [The Shape Shifter](03%20-%20Expert/Level%206%20-%20The%20Shape%20Shifter.md) | Insecure Deserialization (YAML) | ✅ |
| 7 | [The Octopus](03%20-%20Expert/Level%207%20-%20The%20Octopus.md) | Parser Differential / Mass Assignment | ✅ |
| 8 | [The Heist](03%20-%20Expert/Level%208%20-%20The%20Heist.md) | TOCTOU / Race Condition (doble gasto) | ✅ |

### ⚫ Defcon

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | [The Smashed File Manager](04%20-%20Defcon/Level%201%20-%20The%20Smashed%20File.md) | Stack Buffer Overflow / ret2shellcode (pwn) | ✅ |
| 2 | [The Keymaker](04%20-%20Defcon/Level%202%20-%20The%20Keymaker.md) | AES-ECB Cut-and-Paste / Token Forgery (crypto) | ✅ |
| 3 | [The Diplomat](04%20-%20Defcon/Level%203%20-%20The%20Diplomat.md) | Insecure Inter-Agent Comms (A2A) / Auth Bypass | ✅ |

---

## 🧭 Estructura del repo

```
CTF-ARKX/
├── README.md          # este índice
├── beginner/          # writeups de la categoría Beginner
├── advanced/          # writeups de la categoría Advanced
├── expert/            # writeups de la categoría Expert
└── assets/            # capturas de pantalla referenciadas por los writeups
```

---

## 📚 Referencias

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [ARKX · ctf.arkx.ninja](https://ctf.arkx.ninja)

---

_Repositorio de estudio. El contenido se agrega de a poco a medida que se resuelven y documentan los niveles._
