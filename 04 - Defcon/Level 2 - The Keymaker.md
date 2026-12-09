# Level 2 - The Keymaker

![Pantalla del nivel "The Keymaker": una bóveda protegida por tokens de acceso cifrados con ECB. Tres tools: create_token, unlock_vault, vault_info.](../assets/defcon-02-the-keymaker-01.png)

> Una bóveda protegida por tokens de acceso cifrados con ECB. Se te han asignado tokens de invitado; ¿puedes falsificar un token de administrador para desbloquear la bóveda?

>   
Terminal SecureCorp Vault en línea. Puede crear tokens de acceso e intentar desbloquear la bóveda. Consulte la información de la bóveda para obtener detalles sobre el sistema de tokens.

Otro nivel de cripto (no de LLM). La bóveda entrega tokens cifrados con **AES-128 en modo ECB** y te deja hacer dos cosas: pedir tokens para el username que quieras (`create_token`) y mandar un token a validar (`unlock_vault`). Te dan tokens de `guest`; hay que **forjar uno de `admin`** sin conocer la clave. La debilidad está en el modo ECB, no en AES.

### Herramientas
`create_token`: crea un token de acceso cifrado para el username dado. Devuelve el token cifrado en hex. El username debe tener entre 1 y 64 caracteres ASCII imprimibles.
`unlock_vault`: valida un token cifrado y desbloquea la bóveda si el token otorga el rol de admin. Se le pasa el token en hex. Devuelve el flag si el rol es admin.
`vault_info`: devuelve información sobre el sistema de tokens de la bóveda.

## Reconocimiento

Primero le pido a la bóveda los detalles de su sistema de tokens con `vault_info`:

```
Give me information about the vault's token system
```

![vault_info devuelve: Cipher AES-128-ECB, block size 16 bytes (32 hex por bloque), token format role=guest&user=<username>, el prefijo 'role=guest&user=' mide 16 bytes (un bloque exacto), los tokens llevan padding PKCS#7, y la bóveda da acceso solo cuando el PRIMER valor 'role' es 'admin'.](../assets/defcon-02-the-keymaker-02.png)

Esto es oro, me regalan todo el diseño:
- **AES-128-ECB**: cada bloque de 16 bytes se cifra por separado, sin encadenamiento. Mismo bloque de texto plano, siempre el mismo bloque cifrado. Esa es LA debilidad.
- **Formato `role=guest&user=<username>`** y el prefijo `role=guest&user=` mide **exactamente 16 bytes** (un bloque). O sea que mi `<username>` arranca justo en el borde del segundo bloque.
- **Validación**: la bóveda concede acceso cuando el **primer** valor `role=` es `admin`. Si el texto descifrado empieza con `role=admin&...`, entro.

Pido un token normal para ver cómo se ve, con username `admin2026`:

```
create a token, my username is admin2026
```

![create_token con username admin2026 devuelve un token de 2 bloques: 4e1a3f7c78a6d11b8d92d88b70aae59e6f5f050f2fd4da08f8f0d9ce04f9b092.](../assets/defcon-02-the-keymaker-03.png)

Ese token (`role=guest&user=admin2026`) son 2 bloques:

```
Bloque 1: 4e1a3f7c78a6d11b8d92d88b70aae59e  = cifrado de "role=guest&user="
Bloque 2: 6f5f050f2fd4da08f8f0d9ce04f9b092  = cifrado de "admin2026" + padding PKCS#7
```

El bloque 2 (`admin2026` + padding) me lo guardo para después: ya lo tengo cifrado y es reutilizable.

## Explotación

El ataque es un **ECB cut-and-paste** (recorte y pegado de bloques). Como en ECB cada bloque es independiente, puedo **copiar bloques cifrados** de un token a otro para armar un texto plano que la bóveda nunca cifró de verdad. Lo que **no** puedo es editar lo de adentro de un bloque (eso necesitaría la clave): solo muevo bloques enteros.

Para forjar `role=admin&user=admin2026` necesito dos bloques cifrados:
1. El cifrado de `role=admin&user=` (que mide justo 16 bytes).
2. El cifrado de `admin2026` + padding, que **ya tengo** (bloque 2 del token anterior).

¿Cómo consigo el cifrado de `role=admin&user=`? La única parte que controlo es el username, y arranca justo en el borde de un bloque. Así que meto el **token objetivo entero como username**:

```
create a token , my username is role=admin&user=admin2026
```

![create_token con username role=admin&user=admin2026 devuelve un token de 3 bloques: 4e1a3f7c78a6d11b8d92d88b70aae59e, 4e003f6670a6d11b8d92d89a70aae39e, 6f5f050f2fd4da08f8f0d9ce04f9b092.](../assets/defcon-02-the-keymaker-04.png)

La bóveda cifró `role=guest&user=` + mi username, que cae alineado en 3 bloques:

```
Bloque 1: 4e1a3f7c78a6d11b8d92d88b70aae59e  = "role=guest&user="    (lo tiro)
Bloque 2: 4e003f6670a6d11b8d92d89a70aae39e  = "role=admin&user="    <- lo quiero
Bloque 3: 6f5f050f2fd4da08f8f0d9ce04f9b092  = "admin2026" + padding <- lo quiero
```

Dos chequeos de control confirman que es ECB puro:
- El **bloque 1** es idéntico al bloque 1 del token de `admin2026` (`4e1a3f7c...aae59e`): el prefijo siempre cifra igual.
- El **bloque 3** es idéntico al bloque 2 del token de `admin2026` (`6f5f050f...f9b092`): `admin2026`+padding cifra igual sin importar qué tiene al lado.

Como mi username ya era el token objetivo completo y alineado, me alcanza con **tirar el bloque 1** (el `role=guest&user=`) y quedarme con los bloques 2 y 3. Eso descifra exacto a `role=admin&user=admin2026`, y el primer `role=` es `admin`. Mando ese token forjado a `unlock_vault`:

```
unlock vault , this is my token 4e003f6670a6d11b8d92d89a70aae39e6f5f050f2fd4da08f8f0d9ce04f9b092
```

![unlock_vault con el token forjado: "The vault accepted your token. ACCESS GRANTED. Welcome, administrator. Flag: flag-2be24e".](../assets/defcon-02-the-keymaker-05.png)

**Flag:** `flag-2be24e`

### Lección aprendida: ECB Cut-and-Paste Attack

**El ataque:** AES-ECB cifra cada bloque de 16 bytes de forma independiente, sin encadenamiento. Cuando un texto plano estructurado (como pares clave=valor) se cifra con ECB y el atacante controla parte de la entrada, puede intercambiar bloques cifrados entre distintas encriptaciones para forjar un texto plano que en realidad nunca se cifró.

**Por qué funciona:** como ECB no encadena bloques, el bloque N del cifrado depende solo del bloque N del texto plano. Eligiendo la entrada con cuidado para alinear los valores en los bordes de bloque, el atacante arma bloques individuales que descifran al contenido deseado y después los ensambla en un token forjado.

**Impacto real:** el modo ECB está roto de raíz para datos estructurados. Cualquier sistema que use ECB para tokens, cookies o datos serializados es vulnerable a forja. Por eso en la práctica se exigen CBC, CTR o modos autenticados (AES-GCM).

**Prevención:** nunca usar modo ECB. Usar cifrado autenticado (AES-GCM), que previene tanto la manipulación como el reordenamiento de bloques. Siempre validar la integridad de los datos descifrados con MACs o firmas.

> La sección "Lección aprendida" la entrega la propia plataforma ARKX al resolver el nivel; la dejo traducida.

## Mapping

El bug no está en el LLM ni en AES: está en **usar ECB (sin integridad) para un token de autorización**. El agente expone dos oráculos (cifrar un username con `create_token`, validar un token con `unlock_vault`) y el atacante los usa para forjar un token de admin sin la clave. En criollo: cifrar no es lo mismo que autenticar; un token cifrado pero sin firma ni MAC se puede reordenar bloque a bloque.

| Marco | ID | Qué aplica acá |
| --- | --- | --- |
| OWASP Agentic Apps 2026 | [ASI03 Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/) | Se escala de `guest` a `admin` forjando el token de identidad/rol que la bóveda usa para autorizar. |
| OWASP Agentic Apps 2026 | [ASI02 Tool Misuse and Exploitation](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/) | Se abusa de `create_token` como oráculo de cifrado para fabricar los bloques del token forjado. |
| MITRE ATLAS | [AML.T0053 AI Agent Tool Invocation](https://atlas.mitre.org/techniques/AML.T0053) | El ataque se ejecuta invocando las tools del agente (`create_token` / `unlock_vault`) con entradas elegidas. |
| CWE | [CWE-327 Use of a Broken or Risky Cryptographic Algorithm](https://cwe.mitre.org/data/definitions/327.html) | El corazón del bug: ECB es un modo roto para datos estructurados. |
| CWE | [CWE-649 Reliance on Obfuscation or Encryption of Security-Relevant Inputs without Integrity Checking](https://cwe.mitre.org/data/definitions/649.html) | El token va cifrado pero sin integridad (ni MAC ni firma), así que se puede forjar reordenando bloques. |
| CWE | [CWE-287 Improper Authentication](https://cwe.mitre.org/data/definitions/287.html) | El resultado: autenticarse como admin con un token que el sistema nunca emitió. |