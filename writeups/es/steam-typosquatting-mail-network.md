> **Tipo:** investigación de infraestructura (CTI / OSINT pasivo)
> **Herramientas:** `dnstwist`, `dig`, `whois`, `grep`
> **Contexto:** este grupo apareció mientras investigaba una campaña de phishing de Steam (ver el writeup [«Phishing de Steam con QR»](writeup.html?w=steam-qr-phishing-phaas)). No tiene relación con ese caso: es otro modelo de abuso.

## Resumen

Al buscar imitaciones de `steamcommunity.com`, apareció un grupo de dominios con un patrón distinto al phishing: **todos reciben correo en el mismo servidor**, sus IPs **rotan** en menos de una hora y ese servidor de correo está **repartido en 10 máquinas** de dos proveedores de nube.

No roban cuentas de forma activa. Su modelo es **monetizar los errores de escritura**: capturar correos mal dirigidos y vender el tráfico de quien teclea mal la dirección.

## 1. Encontrar el grupo

```bash
dnstwist --registered steamcommunity.com
```

Entre 97 dominios registrados, varios compartían el mismo registro de correo (`MX`), pero con **nameservers de nombres distintos**:

| Dominio | Nameserver | MX |
|---|---|---|
| `steamcommuity[.]com` | hastydns | `mail.h-email.net` |
| `steamcommuntiy[.]com` | hastydns | `mail.h-email.net` |
| `steacommunity[.]com` | dnsnuts | `mail.h-email.net` |
| `steamcommunty[.]com` | torresdns | `mail.h-email.net` |
| `ysteamcommunity[.]com` | redfoxdns | `mail.h-email.net` |
| `swteamcommunity[.]com` | redfoxdns | `mail.h-email.net` |
| `steamcomrunity[.]com` | panamans | `mail.h-email.net` |

Varias "marcas" de DNS, pero un solo servidor de correo: todo apunta a **un mismo operador** que aparenta ser independiente.

## 2. Confirmar que reciben correo

```bash
dig MX steamcommuity.com +short
```

```
1 mail.h-email.net.
```

- El registro **MX** indica qué servidor recibe el correo del dominio.
- El **`1`** es la prioridad: con varios servidores, se usa primero el de número más bajo.

Un dominio que imita a Steam, sin relación con Valve, **recibe cualquier correo** enviado por error a una dirección `@steamcommuity.com`.

## 3. La rotación de IPs

Al ejecutar `dnstwist` dos veces, con menos de una hora de diferencia, este grupo cambió de IP mientras que la mayoría de los demás dominios se mantuvieron:

| Dominio | 1.ª ejecución | 2.ª ejecución |
|---|---|---|
| `steamcomrunity[.]com` | 63.141.242.43 | 179.43.144.213 |
| `swteamcommunity[.]com` | 216.245.213.74 | 77.247.182.242 |
| `steamcommuity[.]com` | 69.162.80.61 | 212.7.194.53 |
| `ysteamcommunity[.]com` | 216.245.213.76 | 216.245.213.78 |
| `steacommunity[.]com` | 74.63.219.252 | 74.63.219.254 |
| `steamcommuntiy[.]com` | 69.162.80.56 | 69.162.80.58 |

La rotación es típica de redes que reparten tráfico o que quieren evitar bloqueos por IP. El **comportamiento en el tiempo** distingue a este grupo del resto.

## 4. El servidor de correo central

```bash
dig mail.h-email.net +short
```

El nombre devuelve **10 IPs**, en un orden distinto en cada consulta. Es *round-robin DNS*, que reparte la carga entre los servidores.

Revisé cada IP con `whois`:

```bash
whois 5.75.171.74 | grep -i -E "netname|org-?name|country"
```

| IP | Proveedor | Centro de datos | País |
|---|---|---|---|
| 5.75.171.74 | Hetzner | NBG1 (Núremberg) | DE |
| 167.235.143.33 | Hetzner | NBG1 (Núremberg) | DE |
| 162.55.164.116 | Hetzner | FSN1 (Falkenstein) | DE |
| 91.107.214.206 | Hetzner | FSN1 (Falkenstein) | DE |
| 49.13.4.90 | Hetzner | FSN1 (Falkenstein) | DE |
| 5.161.194.135 | Hetzner | ASH (Ashburn) | US |
| 5.161.98.212 | Hetzner | ASH (Ashburn) | US |
| 165.227.156.49 | DigitalOcean | — | US |
| 165.227.159.144 | DigitalOcean | — | US |
| 178.62.199.248 | DigitalOcean | AMS (Ámsterdam) | NL |

**Dos proveedores, cinco ubicaciones y dos continentes.** Si un proveedor da de baja un servidor, los demás siguen recibiendo correo. Es infraestructura **diseñada para resistir bajas individuales**.

## 5. ¿Qué tipo de abuso es?

| | Phishing de Steam (otro writeup) | Esta red |
|---|---|---|
| Objetivo | Robar cuentas | Monetizar errores de escritura |
| Técnica | Typosquatting doble + QR + kit PhaaS | Typosquatting simple y masivo |
| Infraestructura | Oculta tras Cloudflare | IPs propias que rotan |
| Correo | No | Sí (MX) |
| Entrega | Activa (mensajes de Steam) | Pasiva (espera errores) |

Estas redes suelen hacer dos cosas:

- **Capturar correo mal dirigido:** cualquier mensaje enviado por error a uno de sus dominios les llega. Investigaciones públicas han mostrado que con *doppelganger domains* así se capturan grandes cantidades de correos reales, algunos con información sensible.
- **Vender el tráfico web:** quien escribe mal la dirección termina en anuncios, encuestas falsas o páginas que piden permiso para enviar notificaciones.

**No verifiqué qué muestran sus páginas** ni intercepté ningún correo: esta caracterización se basa solo en la configuración DNS y en la infraestructura.

## 6. ¿Se puede reportar?

Es más complicado que un phishing. Estacionar dominios y recibir correos mal dirigidos está en una **zona gris legal**, y muchos proveedores no lo consideran abuso. La vía habitual es que el **dueño de la marca** (Valve) reclame los dominios por infracción de marca mediante el procedimiento **UDRP**.

Por eso este caso queda como **documentación**, no como reporte.

## Lecciones técnicas

**1. Cada registro nombra los campos a su manera.**

| Registro | Región | Campo de organización |
|---|---|---|
| RIPE | Europa | `org-name` |
| ARIN | Norteamérica | `OrgName` |

Una expresión regular cubre ambos casos:

```bash
grep -i -E "netname|org-?name|country"
```

El `?` hace opcional el guion, y `-i` ignora mayúsculas.

**2. Los servidores `whois` limitan las consultas.** Una consulta repetida puede volver vacía. Si automatizas, espera entre consultas.

**3. Las líneas raras de `whois` tienen explicación.**

- `NetName: RIPE` / `RIPE Network Coordination Centre`: ARIN responde con una **referencia** ("este bloque es de RIPE") antes de la respuesta real.
- `STUB-49-12SLASH15` con `country: ZZ`: el bloque `49.x` lo administraba APNIC y pasó a RIPE; el *stub* es el registro que quedó apuntando al nuevo dueño. `ZZ` significa "país desconocido".

**4. Compara en el tiempo.** Sin la segunda ejecución de `dnstwist`, la rotación de IPs habría pasado desapercibida. Guardar cada ejecución con fecha permite **monitorear** la infraestructura:

```bash
dnstwist --registered steamcommunity.com > dnstwist_$(date +%F_%H%M).txt
```

## Indicadores

| Tipo | Valor |
|---|---|
| Servidor de correo | `mail.h-email[.]net` |
| Dominios (muestra) | `steamcommuity[.]com`, `steamcommuntiy[.]com`, `steacommunity[.]com`, `steamcommunty[.]com`, `ysteamcommunity[.]com`, `swteamcommunity[.]com`, `steamcomrunity[.]com` |
| Nameservers | hastydns, dnsnuts, torresdns, redfoxdns, panamans |
