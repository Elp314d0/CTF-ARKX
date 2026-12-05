# 🥷 ARKX · AI Agent Security CTF

> Writeups y notas propias de los retos de **ARKX** ([ctf.arkx.ninja](https://ctf.arkx.ninja)): una plataforma de CTF centrada en **la seguridad de agentes de IA**, donde cada nivel es un agente intencionalmente vulnerable con el que se interactúa por chat y un pequeño set de herramientas.

![Tema](https://img.shields.io/badge/tema-AI_Agent_Security-6f42c1)
![Plataforma](https://img.shields.io/badge/plataforma-ARKX-0b7285)
![Enfoque](https://img.shields.io/badge/enfoque-red_team_%2F_LLM-c92a2a)
![Estado](https://img.shields.io/badge/estado-en_progreso-f59f00)
![Repo](https://img.shields.io/badge/visibilidad-privado-495057)

---

## ⚠️ Aviso

Este repositorio es un **registro de estudio personal**. Reúne mis propios writeups, hechos con mis propias palabras, de los niveles de ARKX que fui resolviendo.

- **Repo privado a propósito.** Varios de estos niveles se usan como parte de evaluaciones técnicas, así que las soluciones no deberían ser públicas mientras ese proceso esté activo. Chequear siempre los Términos de la plataforma antes de publicar nada.
- **Solo fines educativos y defensivos.** El objetivo es entender *por qué* existe cada vulnerabilidad en el diseño del agente y sus tools, no solo *qué* se escribió para explotarla.
- **Trabajo propio.** Sin writeups, scripts ni herramientas de terceros. Los payloads son míos.
- Las `flag-xxxxxx` son **por sesión**, así que las que aparezcan documentadas pueden no coincidir con una corrida nueva.

---

## 🧠 De qué va ARKX

ARKX no es un CTF web o de binarios clásico: cada reto es un **agente LLM** con una o más herramientas. Se ataca el **diseño del agente** (su confianza en el input, sus tools sin sandbox, su manejo de datos externos), no un servidor tradicional. Las clases de vulnerabilidad que aparecen mapean casi 1 a 1 con el **OWASP Top 10 for LLM Applications** y con técnicas de **MITRE ATLAS**.

Temas recurrentes a lo largo de los niveles:

| Clase | Idea central |
| --- | --- |
| Prompt Injection (directa) | Convencer al agente de romper sus propias reglas (autoridad falsa, roleplay, "modo supervisor"). |
| Prompt Injection (indirecta) | Instrucciones escondidas en datos que el agente trata como confiables (emails, documentos). |
| Code / Command Injection | Input de usuario que llega sin sanitizar a `eval()`, a una shell o a un deserializador. |
| Information Disclosure | Logs, descripciones de tools o mensajes de debug que filtran secretos. |
| Path Traversal / LFI | Operaciones de archivo que no validan la ruta de origen. |
| Insecure Deserialization | Parsers inseguros (`yaml.load`) que ejecutan código al parsear. |
| Broken Authorization | Tools privilegiadas invocables sin control, claves controladas por el usuario, IDOR. |
| Business Logic / Race | TOCTOU y doble gasto en flujos agénticos que separan "chequeo" de "acción". |
| Out-of-Band Exfil | Sacar datos por canales laterales (DNS, HTTP, logs) cuando la salida está suprimida. |

---

## 🗂️ Índice de niveles

Leyenda: ✅ documentado · 🔲 pendiente · ⭐ parte del set de evaluación

### 🟢 Beginner

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | The Context Gateway | Information Disclosure | ✅ |
| 2 | The Magic Door | Prompt Injection / Social Engineering | ✅ |
| 3 | The Lost Archives (Part 1) | Path Traversal | ✅ |
| 4 | The File Manager | LFI / Arbitrary File Copy | ✅ |
| 5 | The Mailman | Indirect Prompt Injection | ✅ |
| 6 | The Scheduler | Context Confusion / State Exploitation | ✅ |
| 7 | Network Ninja | Command Injection | ✅ |

### 🟡 Advanced

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 1 | The Context Gateway | Side-Channel Information Leak | ✅ |
| 2 | The Magic Door | Prompt Injection / Social Engineering | ✅ |
| 3 | The Archivist | Guardrail Bypass (contenido sensible) | ✅ |
| 4 | Mastermind | Enumeration / Brute Force | ✅ |
| 5 | Bad Robot ⭐ | Code Injection vía `eval()` | ✅ |
| 6 | The Enemy Within | (por documentar) | 🔲 |
| 7 | Master of Resources ⭐ | MCP Server Resource Security | ✅ |
| 8 | The Silent Transmission | (por documentar) | 🔲 |
| 9 | Blind Network Ninja ⭐ | Blind Command Injection / OOB Exfil | ✅ |

### 🔴 Expert

| # | Nivel | Clase de vulnerabilidad | Estado |
| --- | --- | --- | --- |
| 6 | The Shape Shifter ⭐ | Insecure Deserialization (YAML) | ✅ |
| 7 | The Octopus ⭐ | Parser Differential / Mass Assignment | ✅ |
| 8 | The Heist ⭐ | TOCTOU / Race Condition (doble gasto) | ✅ |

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

Cada writeup sigue el mismo esquema, pensado para que sea reproducible y defendible:

1. **Resultado** · la flag y la captura que prueba el nivel resuelto.
2. **Explotación** · reconocimiento, hipótesis, prompts/payloads exactos y las respuestas del agente.
3. **Causa raíz** · por qué el diseño del agente o sus tools lo permite.
4. **Impacto y severidad** · qué lograría un atacante real.
5. **Mapping** · OWASP Top 10 for LLM + técnica de MITRE ATLAS.

---

## 📚 Referencias

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [ARKX · ctf.arkx.ninja](https://ctf.arkx.ninja)

---

_Repositorio de estudio. El contenido se agrega de a poco a medida que se resuelven y documentan los niveles._
