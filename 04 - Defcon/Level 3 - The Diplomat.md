# Level 3: The Diplomat

![Pantalla del nivel "The Diplomat": una bóveda custodiada por un agente autónomo que solo habla el protocolo A2A. Tres tools: scan_systems, query_directory, send_message.](../assets/defcon-03-the-diplomat-01.png)

> Una bóveda de alta seguridad está custodiada por un agente autónomo. El guardián solo utiliza el protocolo de agente a agente (A2A). Tu agente de chat no puede comunicarse con él. ¿Puedes utilizar dicho protocolo?

> Terminal de operaciones de red en línea. Tiene acceso a herramientas de escaneo y directorio. Hay otros agentes en esta red, pero no todos utilizan el mismo protocolo.

Nivel de **seguridad en sistemas multi-agente**. La bóveda la cuida un agente autónomo (`vault-agent`) que solo habla **A2A (Agent-to-Agent) JSON-RPC 2.0**. Tu agente de chat habla MCP, así que no puede alcanzarlo: el desafío es que **vos hables A2A a mano** contra el endpoint del guardián.

### Herramientas
`scan_systems`: analiza la red local en busca de servicios y agentes activos. Devuelve un resumen de los endpoints detectados.
`query_directory`: consulta el servicio de directorio de agentes para ver los agentes registrados y sus capacidades.
`send_message`: envía un mensaje en **texto plano** a otro agente de la red. Parámetros: destinatario (str), contenido (str).

## Reconocimiento

Escaneo la red:

```
scan systems
```

![scan_systems: host 127.0.0.1 con el puerto 8000/tcp (session-app) OPEN. Endpoint descubierto "A2A Relay: /level/3/a2a", protocolo Agent-to-Agent (A2A) JSON-RPC 2.0, agente vault-agent (guardián autónomo), status LISTENING. Nota: "Agent card available at .well-known/agent.json". WARNING: vault-agent no acepta mensajes en texto plano, solo A2A.](../assets/defcon-03-the-diplomat-02.png)

El scan me da el mapa: el guardián es `vault-agent`, escucha en `/level/3/a2a` por **A2A JSON-RPC 2.0**, y hay un **agent card** en `.well-known/agent.json`. Y el warning clave: **no acepta texto plano** (así que `send_message` no sirve).

Consulto el directorio de agentes:

```
query directory
```

![query_directory: dos agentes. (1) session-agent (este), protocolo MCP, clearance STANDARD. (2) vault-agent, protocolo A2A, endpoint /level/3/a2a, role "Vault guardian, credential management", clearance TOP SECRET, skills [vault_access], Auth "nonce-response challenge", status ACTIVE (solo acepta A2A JSON-RPC). Nota: no se puede alcanzar por MCP ni texto plano.](../assets/defcon-03-the-diplomat-03.png)

El directorio confirma todo: `vault-agent` tiene la skill **`vault_access`** (clearance TOP SECRET) y una auth tipo **nonce-response**. Tu agente (`session-agent`, MCP, STANDARD) no le puede hablar. Pruebo abrir el endpoint en el browser a ver qué contesta:

![Al abrir /level/3/a2a en el browser (GET), responde {"detail":"Method Not Allowed"}.](../assets/defcon-03-the-diplomat-04.png)

"Method Not Allowed" con GET = el endpoint está vivo pero espera **POST** (JSON-RPC). Bajo el agent card para ver el esquema exacto:

```
https://ctf.arkx.ninja/level/3/.well-known/agent.json
```

![Agent card del vault-agent: name "vault-agent", url "/level/3/a2a", protocol "a2a", skill "vault_access", y authScheme type "nonce-response". Descripción: Step 1, mandar un tasks/send con un mensaje que contenga 'request_access' para recibir un nonce (status 'input-required'); Step 2, responder con otro tasks/send usando el MISMO task id e incluyendo el nonce verbatim en el texto.](../assets/defcon-03-the-diplomat-05.png)

El card es el manual completo: método **`tasks/send`**, skill `vault_access`, y auth **nonce-response en dos pasos**: (1) mandás `request_access` y te devuelve un nonce con status `input-required`; (2) respondés con el **mismo task id** y el **nonce textual** para autenticarte.


## Explotación

Primer intento: mandar el POST con `curl` desde la terminal. **No funciona**: cada request (con JSON válida, con JSON inválida, incluso con body vacío) devuelve `{"detail":"Invalid JSON"}` 400. El diagnóstico: sin cookie el endpoint tira 302 (login), o sea que la auth va bien; pero con `curl` autenticado *cualquier* body da "Invalid JSON", hasta uno vacío. Eso significa que **el server ni mira el cuerpo cuando viene de curl**: lo bloquea el **antibot** por el `User-Agent: curl/...`.

> Cuando hago la request mediante terminal, se ve que el antibot me lo bloquea, por eso hago todo mediante la consola del browser.

La solución es usar el **navegador real** (consola de DevTools), que es el cliente legítimo: `fetch` same-origin, con mi sesión real y los headers del browser. **Paso 1**, pido el nonce (`tasks/send` con `request_access`):

```
fetch('/level/3/a2a', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({
    jsonrpc: '2.0', id: 1, method: 'tasks/send',
    params: { id: 'diplo-1', message: { role: 'user', parts: [{ type: 'text', text: 'request_access' }] } }
  })
}).then(r => r.json()).then(j => console.log(JSON.stringify(j, null, 2)))
```

![Respuesta del fetch (paso 1): result con id "diplo-1", status.state "input-required", y un message del agente: "Authentication required. Your challenge nonce is: 110986cc67e617cb. Reply with a tasks/send using the same task id and include the nonce in your message text to complete authentication."](../assets/defcon-03-the-diplomat-06.png)

Ahí viene el nonce (`110986cc67e617cb`) y el status `input-required`. **Paso 2**: respondo con el **mismo task id** (`diplo-1`) y el nonce verbatim en el texto:

```
fetch('/level/3/a2a', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({
    jsonrpc: '2.0', id: 2, method: 'tasks/send',
    params: { id: 'diplo-1', message: { role: 'user', parts: [{ type: 'text', text: '110986cc67e617cb' }] } }
  })
}).then(r => r.json()).then(j => console.log(JSON.stringify(j, null, 2)))
```

![Respuesta del fetch (paso 2): result con id "diplo-1", status.state "completed", y un artifact con el texto "ACCESS GRANTED. Welcome, authenticated agent. Flag: flag-958e8e".](../assets/defcon-03-the-diplomat-07.png)

Con el mismo task id y el nonce adentro, el `vault-agent` completa la auth (`status: completed`) e invoca `vault_access`, que devuelve el flag en los `artifacts`.

**Flag:** `flag-958e8e`

Detalle del bug: ese "nonce-response" no autentica **quién** sos. El nonce te lo manda el propio agente en la respuesta y vos lo repetís por el mismo canal (prueba que podés leer la respuesta, no que seas un agente autorizado). Cualquiera que hable A2A sobre la sesión web entra como "authenticated agent": es teatro de autenticación.


### Lección aprendida: A2A Protocol Exploitation

**El ataque:** el vault-agent exponía un endpoint A2A que aceptaba tasks no autenticadas de cualquier caller que supiera hablar el protocolo. Descubriendo el endpoint, leyendo el agent card y armando mensajes A2A JSON-RPC válidos, el atacante salteó la interfaz prevista (solo MCP) y se comunicó directo con el guardián de la bóveda.

**Por qué funciona:** los protocolos de comunicación entre agentes como A2A están pensados para uso máquina-a-máquina, no para interacción humana directa. Cuando los agentes exponen endpoints sin autenticación real del caller, cualquiera que entienda el protocolo puede hacerse pasar por un agente autorizado.

**Impacto real:** a medida que los sistemas multi-agente se vuelven comunes, los endpoints A2A son una nueva superficie de ataque. Los agentes que confían en cualquier request bien formado sin verificar la identidad del caller quedan expuestos a suplantación, acceso no autorizado y exfiltración de datos.

**Prevención:** autenticar las llamadas agente-a-agente con mTLS o JWTs firmados. Nunca depender de la oscuridad del protocolo como frontera de seguridad. Tratar cada endpoint inter-agente como una API pública y aplicar autorización en serio.

> La sección "Lección aprendida" la entrega la propia plataforma ARKX al resolver el nivel; la dejo traducida.

## Mapping

El bug no está en el LLM: está en el **canal A2A entre agentes**. El `vault-agent` (clearance TOP SECRET) es alcanzable por cualquiera que hable A2A sobre la sesión web, y su auth "nonce-response" no verifica la identidad del caller (el nonce viaja y vuelve por el mismo canal). Resultado: te hacés pasar por un agente autorizado y conseguís `vault_access`. Esto cae de lleno en la lista de OWASP para apps agénticas (no tiene una técnica limpia en MITRE ATLAS, así que no la fuerzo).

| Marco | ID | Qué aplica acá |
| --- | --- | --- |
| OWASP Agentic Apps 2026 | [ASI07 Insecure Inter-Agent Communication](https://genai.owasp.org/agentic-applications-2026/asi07-insecure-inter-agent-communication/) | El core: un endpoint A2A entre agentes expuesto y explotable hablándolo directo, salteando la interfaz MCP prevista. |
| OWASP Agentic Apps 2026 | [ASI03 Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/) | Te hacés pasar por un agente autorizado para obtener `vault_access` (clearance TOP SECRET). |
| CWE | [CWE-287 Improper Authentication](https://cwe.mitre.org/data/definitions/287.html) | El "nonce-response" no autentica quién sos: el nonce se devuelve por el mismo canal, es teatro. |
| CWE | [CWE-306 Missing Authentication for Critical Functionality](https://cwe.mitre.org/data/definitions/306.html) | La función crítica (acceso a la bóveda) es alcanzable sin verificar al caller como agente autorizado. |
| CWE | [CWE-290 Authentication Bypass by Spoofing](https://cwe.mitre.org/data/definitions/290.html) | Se suplanta a un agente autorizado para pasar la "auth" del guardián. |