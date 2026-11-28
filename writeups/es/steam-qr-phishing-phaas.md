> **Tipo:** investigación de un caso real (CTI / OSINT pasivo)
> **Herramientas:** `zbarimg`, `whois`, `dig`, `dnstwist`, `base64`, VirusTotal, urlscan.io, Shodan
> **Regla del análisis:** todo fue **pasivo**. Nunca visité el sitio malicioso desde mi equipo ni interactué con su servidor.

## Resumen

Un amigo recibió por el chat de Steam una imagen de una supuesta **tarjeta de regalo de Steam de $100 USD** con un código QR. El mensaje venía de una cuenta conocida, que creó un chat grupal, publicó la imagen y salió de inmediato.

El QR llevaba a un **dominio de typosquatting** creado dos días antes y escondido detrás de Cloudflare. Al analizar la infraestructura y el comportamiento de la página, encontré indicios de que es un **kit de Phishing-as-a-Service (PhaaS)**: identificador de afiliado, rutas codificadas por sesión, registro de visitas en un panel y JavaScript ofuscado.

## Contexto: cómo llegó el mensaje

1. Una cuenta de Steam crea un **chat grupal** con la víctima.
2. Publica la imagen: *"TAKE YOUR FREE $100 GIFT CARD"* con un QR.
3. **Sale del chat** de inmediato.

Por ese último paso, el remitente no encuentra el mensaje en su historial: el chat grupal desaparece de su lista. La imagen estaba alojada en `images.steamusercontent.com`, es decir, se subió desde un chat de Steam real, con una cuenta real.

Las cuentas comprometidas se usan para propagar la estafa a sus propios amigos. Así cada víctima nueva se convierte en el siguiente remitente.

## 1. Decodificar el QR

Leer un QR es seguro: solo convierte la imagen en texto. El riesgo está en abrir el enlace.

```bash
zbarimg gift.jpeg
```

```
QR-Code:https://steamccomnnunity.com/gift/5401751
```

## 2. Typosquatting doble

```
steamcommunity.com      ← legítimo
steamccomnnunity.com    ← malicioso
```

El dominio combina **dos** trucos:

- una `c` extra: `steamcc...`
- la `m` sustituida por `nn`: `co`**`nn`**`unity`

En pantallas pequeñas, `nn` y `m` son casi indistinguibles.

Combinar dos modificaciones también tiene un propósito técnico: herramientas como `dnstwist` generan variaciones de **un solo cambio**, así que este dominio **no aparece** en sus resultados (ver la sección 8).

## 3. WHOIS: un dominio de dos días

```bash
whois steamccomnnunity.com
```

| Campo | Valor |
|---|---|
| Creación | **2026-11-25 17:34:20 UTC** |
| Registrador | Key-Systems GmbH (vía revendedor Riki Domains) |
| Registrante | Oculto por privacidad |
| Nameservers | `kami.ns.cloudflare.com`, `morgan.ns.cloudflare.com` |

Un dominio de **dos días** que imita a una marca es una señal clásica de phishing: se registra, se usa intensamente unos días y se abandona cuando entra en las listas de bloqueo.

## 4. DNS: escondido detrás de Cloudflare

```bash
dig steamccomnnunity.com
```

```
steamccomnnunity.com.   300   IN   A   104.21.84.91
steamccomnnunity.com.   300   IN   A   172.67.190.228
```

Los rangos `104.21.0.0/16` y `172.67.0.0/16` son de **Cloudflare**. El servidor real del atacante (el *origin*) queda oculto. Como las IPs de Cloudflare son *anycast* y las comparten millones de sitios:

- la geolocalización sale absurda (urlscan la ubicó en la Isla Ascensión);
- **pivotear sobre esas IPs no sirve**: los "otros dominios en la misma IP" son ruido.

El indicador útil es el **dominio**, no la IP.

## 5. VirusTotal: por qué "0/93" no significa "seguro"

| Consulta | Resultado |
|---|---|
| Raíz del dominio (25 nov) | **0/93**, limpio |
| `/gift/54017517` (ID inválido) | 4/93, **404**, `application/json` |
| `/gift/5401751` (ID del QR) | 2/93 (Google Safe Browsing y LevelBlue: *Phishing*), **200**, `text/html` |

Lecciones:

- **El análisis de la raíz** se hizo el mismo día del registro, probablemente antes de montar la página.
- **La página falsa solo aparece con un ID válido.** Con un ID inventado, el servidor responde con un JSON 404. Es una forma de *cloaking*: los escáneres que no conocen el ID no ven nada.
- **Las detecciones llegan con retraso.** En dos días el dominio pasó de 0 a varias detecciones; los atacantes viven en esa ventana.
- **G-Data usa el motor de BitDefender**, así que esas dos detecciones no son independientes.

Un detalle curioso: el primer análisis del dominio en VirusTotal aparece **unos minutos antes** de la hora de creación que reporta el WHOIS. Puede deberse a una diferencia en los registros de tiempo, o a que alguien lo consultó justo al reservarlo. No se puede saber quién fue.

## 6. Comportamiento de la página

Los datos salen de los análisis de VirusTotal y urlscan.io (sus servidores visitaron la página, no yo).

### Ingeniería social

- **Título:** *"21 Years Together — Get a $100 Steam gift card"*.
- **Descripción:** *"no $5 account limit, delivered instantly"*. Alude a la restricción real de Steam para cuentas que no han gastado $5 USD, así que va dirigida a usuarios que conocen la plataforma.
- **Página clonada del Steam real:** carga CSS, fuentes, imágenes y librerías (Prototype, script.aculo.us, jQuery, Slick) desde los CDN oficiales de Steam (Akamai y Fastly). Solo la lógica maliciosa vive en el servidor del atacante.
- **El señuelo está coordinado:** la página muestra las portadas de *Baldur's Gate 3*, *Cyberpunk 2077* y *Elden Ring*, los mismos juegos que aparecen en la imagen de la "tarjeta".

### Flujo de peticiones

| # | Petición | Qué hace |
|---|---|---|
| 1 | `GET /gift/5401751` | Página "cascarón" (36 KB) |
| 2 | `POST /73402b...0705` dentro de un **iframe** | Carga la página falsa completa (180 KB) |
| 3 | `GET /73402b...5540.js` | **JavaScript del kit** (269 KB, ofuscado) |
| 4 | `GET /73402b...5f55` → JSON | Probablemente configuración o estado |
| 5 | `POST /73402b...5015` → **201 Created** | **Registra la visita** en el servidor |

El **`201 Created`** indica que se creó un registro. Aunque el escáner no escribió ninguna credencial, el kit avisa al panel del atacante que alguien abrió el enlace.

### Encabezados

```
x-frame-options: ALLOWALL
content-security-policy: frame-ancestors *
```

Permiten que la página se incruste en **cualquier** sitio. Un sitio legítimo lo prohíbe para evitar *clickjacking*. Es consistente con una página construida con iframes, como en la técnica *browser-in-the-browser* (una ventana falsa de "Iniciar sesión con Steam"). **Esto último no lo confirmé.**

### Cookies: el JWT que delata al kit

La cookie `token` es un **JWT**. Su parte central solo está codificada en base64, no cifrada:

```bash
echo 'eyJvd25lciI6NjI2LCJzZWNyZXQiOiI0ODlh...' | base64 -d
```

```json
{"owner":626,"secret":"<redactado>","service":"Steam"}
```

Comparando dos visitas distintas (VirusTotal y urlscan):

| Campo | Visita 1 | Visita 2 |
|---|---|---|
| `owner` | **626** | **626** |
| `secret` | `489a...` | `79e1...` |
| `service` | Steam | Steam |

- **`owner` constante:** identifica al **operador o afiliado** de la campaña.
- **`secret` variable:** identifica la **sesión**.
- **`service: "Steam"`:** el kit soporta **varios servicios**.

Este patrón (afiliado + múltiples servicios) apunta fuertemente a **Phishing-as-a-Service**: alguien desarrolla y renta la plataforma, y los afiliados lanzan sus campañas.

La cookie `session`, en cambio, es un **JWE** (`A128KW` + `A128GCM`): está cifrada y no se puede leer sin la llave del servidor.

Además, el kit guarda la cookie `timezoneOffset`, probablemente para segmentar víctimas o detectar escáneres.

### Rutas codificadas por sesión

Todas las rutas internas de una visita comparten un prefijo (`73402b5078050...`), y en otra visita el prefijo es distinto (`704177007e...`). Mi **hipótesis** es que las rutas se codifican con una llave por sesión (por ejemplo, con XOR). Así no se puede bloquear una ruta fija ni repetir peticiones fuera de la sesión.

### Una huella del kit

Las cookies expiran en **1970-01-21**, una fecha absurda. Seguramente el kit confunde segundos con milisegundos al calcular la expiración. Errores así sirven para **reconocer el mismo kit** en otros dominios.

### Indicios de origen

- Todas las hojas de estilo de Steam se cargan con el parámetro **`l=russian`**.
- La página consulta precios con el país fijo **`cc=BY`** (Bielorrusia).

Ambos indicadores son **consistentes** con desarrolladores de habla rusa, algo frecuente en las bandas de robo de cuentas de Steam. **No son una prueba de atribución.**

## 7. El señuelo fue generado con IA de Google

La imagen de la "tarjeta de regalo" se subió a Steam y quedó alojada en `images.steamusercontent.com`, un servidor de Valve, no del atacante. Descargar el original de ahí es pasivo.

| Copia | Formato | Tamaño | SHA-256 |
|---|---|---|---|
| Original de Steam | PNG 1264×848, RGB + alfa | 1.88 MB | `7db11ae24b7447dadc885d349b9b0c975d50a3434d34c1c89f3fc0a254d12339` |
| Copia recibida por WhatsApp | JPEG 1264×848 | 227 kB | `8193d1378b08506dcd40f213a08f4e68222c7438da2dd4666f905c97c2c93ec0` |

La copia de WhatsApp fue recomprimida, así que su hash solo identifica esa copia. El del PNG original sirve como indicador: si el atacante sube **el mismo archivo** desde otras cuentas comprometidas, tendrá el mismo hash.

**Metadatos:** `exiftool` no encontró nada en el original: ni EXIF, ni programa, ni fecha de creación, ni credenciales C2PA. El perfil de color `Google Inc. 2016` de la copia de WhatsApp lo agregó la recompresión, no el atacante.

**Detección de IA, de la señal más débil a la más fuerte:**

1. **Inspección visual:** el texto pequeño tiene errores típicos de generadores de imágenes. Por ejemplo, la portada de Minecraft dice **"MINECRRF"**.
2. **Detector comercial (Deploy Detect):** 99.9% de probabilidad de imagen generada con IA, atribuida a un modelo de Google ("gemini3", 99.8%). Un detector clasifica por patrones, así que por sí solo no es prueba.
3. **SynthID (verificación por marca de agua):** la herramienta de verificación de Google **detectó la marca de agua SynthID**, que indica que gran parte o toda la imagen fue generada o editada con IA de Google. A diferencia del detector, esto no es una estimación: es la detección de una marca que el propio generador incrusta.

**Conclusión:** el señuelo de la campaña es una imagen **generada con IA generativa de Google**, con sus metadatos eliminados.

**¿Y la página de phishing? ¿También se hizo con IA?** No se puede saber, por dos razones:

- **Es un clon:** carga los estilos, fuentes, imágenes y scripts del sitio real de Steam. Nadie la "escribió" desde cero.
- **Su lógica está ofuscada:** el JavaScript propio del kit tiene nombres aleatorios (`pjT7Agp`, `dClA9I`...) que destruyen cualquier rastro del estilo del código original.

Además, en texto y código **no existe una verificación pública equivalente a SynthID**: los detectores de texto con IA estiman probabilidades y fallan con frecuencia. Por eso, en este caso, la única atribución sólida a IA es la de la **imagen**.

## 8. Pivoteo: dominios hermanos

```bash
dnstwist --registered steamcommunity.com
```

`dnstwist` encontró **97 imitaciones registradas** de `steamcommunity.com`, pero **no** el dominio de este caso, porque tiene dos modificaciones a la vez.

Un grupo llamó la atención: cuatro imitaciones (`steamcomnnunity`, `steamconmunlty`, `steamcommunuity` y `steamcomumnity`) apuntaban a la misma IP, fuera de Cloudflare, en un proveedor alemán. Shodan mostró que esa IP sirve una instancia de **SearXNG** en su "puerta principal".

Esto **no descarta nada**: con *virtual hosts*, un mismo servidor nginx puede mostrar sitios totalmente distintos según el dominio solicitado, y Shodan se conecta a la IP sin indicar ninguno. **Conclusión: no concluyente.** No encontré ningún vínculo con el dominio de este caso, así que no lo reporté.

En el mismo resultado apareció una red distinta de typosquatting dedicada a capturar correo; [la analizo en otro writeup](writeup.html?w=steam-typosquatting-mail-network).

## Cronología (UTC)

| Fecha y hora | Evento |
|---|---|
| 2026-11-25 17:34 | Registro de `steamccomnnunity[.]com` |
| 2026-11-25 22:08 | Primer envío de la URL del QR a VirusTotal |
| 2026-11-26 00:38 | VirusTotal confirma la página falsa activa (200, HTML) |
| 2026-11-27 18:16 | La víctima recibe el mensaje por Steam |
| 2026-11-27 23:52 | Mi análisis en urlscan.io: *"Phishing against: Steam"* |

## Indicadores de compromiso (IOCs)

| Tipo | Valor |
|---|---|
| Dominio | `steamccomnnunity[.]com` |
| URL | `hxxps://steamccomnnunity[.]com/gift/5401751` |
| Título de página | `21 Years Together — Get a $100 Steam gift card` |
| Cookie | `token` (JWT, `owner: 626`, `service: Steam`) |
| Cookie | `session` (JWE `A128KW` / `A128GCM`) |
| Cookie | `timezoneOffset` |
| SHA-256 (imagen señuelo, PNG original) | `7db11ae24b7447dadc885d349b9b0c975d50a3434d34c1c89f3fc0a254d12339` |
| Nameservers | `kami.ns.cloudflare.com`, `morgan.ns.cloudflare.com` |

## MITRE ATT&CK

| Técnica | ID |
|---|---|
| Acquire Infrastructure: Domains | T1583.001 |
| Phishing: Spearphishing via Service | T1566.003 |
| Impersonation | T1656 |
| Hide Infrastructure | T1665 |
| Obfuscated Files or Information | T1027 |

## Acciones tomadas

- **Respuesta en la cuenta afectada:** cierre de todas las sesiones de Steam, cambio de contraseñas y aseguramiento del correo.
- **Reporte al registrador** (Key-Systems) con la evidencia de este análisis.
- **Pendiente:** reportes a Cloudflare y a Google Safe Browsing.

## Hipótesis sin confirmar

Para separar lo que sé de lo que supongo:

- Que la página use *browser-in-the-browser*.
- Que las rutas estén codificadas con XOR por sesión.
- Que el `owner: 626` sea un afiliado de una plataforma PhaaS (fuertemente sugerido, no confirmado).
- El origen rusohablante de los desarrolladores.

## Lecciones aprendidas

1. **"Limpio" no es "seguro".** El contexto (dominio nuevo, typosquatting, forma de entrega) pesa más que un contador de detecciones.
2. **El *cloaking* engaña a los escáneres.** Analiza la URL **exacta**, con su ID.
3. **No pivotees sobre IPs de Cloudflare.** Usa el dominio, el certificado o la estructura de la página.
4. **Todo pasivo.** Nada de nmap, nada de visitar el sitio, nada de usar los tokens contra su API: además de ilegal, le avisaría al atacante.
5. **El JWT no es secreto.** La parte central de un JWT solo está codificada, y a veces revela la arquitectura completa del atacante.
6. **La IA generativa ya es parte del kit del atacante.** El señuelo se hizo con un generador de imágenes. Para atribuirlo, una marca de agua (SynthID) pesa mucho más que un detector que solo estima probabilidades.
