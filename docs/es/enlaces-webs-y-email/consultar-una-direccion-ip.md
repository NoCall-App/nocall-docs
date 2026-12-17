# Consultar una dirección IP

> Página original: [nocall.io/es/documentacion/consultar-una-dirección-ip](https://nocall.io/es/documentacion/consultar-una-direcci%C3%B3n-ip) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Sirve para cualquier dirección IPv4 o IPv6 pública. La ficha viene del registro regional de internet que gestiona el bloque (AFRINIC, APNIC, ARIN, LACNIC o RIPE NCC); el nombre DNS inverso, del DNS público; la comprobación de Tor, de la lista oficial de nodos de salida del Proyecto Tor, y la de centro de datos, de una lista de redes de nube y hosting (AWS, Google Cloud, Azure, OVH, Hetzner…). Algunas VPN de consumo y algunos proveedores de hosting pequeños no están en ella.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/consultar-ip)**

## Para qué sirve

Consulta cualquier dirección IP: la red y la organización a la que está registrada, el país del registro, su nombre DNS inverso y si es una salida de Tor o una red de nube o hosting. Nunca contactamos con la dirección.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

¿Has visto una dirección IP en las cabeceras de un email, en el registro de un servidor o en un aviso de inicio de sesión? Escríbela aquí para ver a quién está registrada. Preguntamos al registro regional de internet que la gestiona, leemos su nombre DNS inverso y miramos si pertenece a la red Tor o a un proveedor de nube o hosting. Nunca nos conectamos a la dirección.

## Cómo usarlo

1. Copia la dirección IP (IPv4, como 193.0.6.139, o IPv6) y pégala, sin puerto ni /24.
2. Pulsa «Consultar la IP». Pedimos al registro regional de internet la ficha del bloque, leemos su nombre DNS inverso y miramos las listas de Tor y de hosting.
3. Lee a quién está registrada la red y qué tipo de red es. Recuerda que el país es donde está registrado el bloque, no donde está el dispositivo.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
193.0.6.139
```

## Interpretar el resultado

Ni rastro de Tor ni de un centro de datos: Esta dirección no pertenece a la red Tor ni a un proveedor de nube o hosting conocido. Encaja con una conexión normal de casa, móvil o empresa, pero no es una prueba: muchas VPN de consumo funcionan sobre redes normales.

Pertenece a una red de nube o hosting: Esta dirección está en la red de un centro de datos. Probablemente es un servidor, una VPN o un proxy, no la conexión de casa o del móvil de una persona.

Es una salida de Tor: Esta dirección está en la lista de nodos de salida del Proyecto Tor. El tráfico que sale de ella viene de la red Tor, así que no dice nada de quién es el usuario ni de dónde está.

Es una dirección privada o reservada: No es una dirección de internet: es privada, local o reservada (por ejemplo, la 192.168.x.x del router de casa). No hemos consultado nada, porque ningún registro tiene una ficha pública de ella.

Es un nodo de salida de Tor: quien esté detrás usa la red Tor para ocultar su propia conexión.

Pertenece a un proveedor de nube o hosting (AWS, Google Cloud, Azure, OVH, Hetzner…): probablemente es un servidor, una VPN o un proxy, no la conexión propia de una persona.

No tiene nombre DNS inverso. Es habitual en conexiones de casa y móviles, y por sí solo no es una mala señal.

Es una dirección privada, local o reservada, que internet nunca ve. No hemos consultado nada.

Donde está registrado el bloque, no donde está el dispositivo.

## Limitaciones

> [!WARNING]
> Esta dirección no pertenece a la red Tor ni a un proveedor de nube o hosting conocido. Encaja con una conexión normal de casa, móvil o empresa, pero no es una prueba: muchas VPN de consumo funcionan sobre redes normales.

La dirección se envía al servidor de NoCall, que pide su ficha al registro y su nombre al DNS. Nunca nos conectamos a la dirección: ni ping ni escaneo de puertos. No guardamos la dirección: solo anotamos que se hizo una comprobación y el tipo de red.

## Si algo falla

Eso no parece una dirección IP. Escribe una sola dirección IPv4 o IPv6, como 193.0.6.139, sin puerto ni /24.

El registro no ha respondido a tiempo, así que no mostramos su ficha.

Has hecho muchas comprobaciones seguidas. Espera un rato y vuelve a intentarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

A quién está registrada una dirección IPv4 o IPv6, según la ficha RDAP de su registro regional de Internet (nombre de la red, identificador, rango, país, organización titular, RIR), con su nombre de DNS inverso y si es un nodo de salida de Tor o una red de nube o de hosting. Nunca se contacta con la dirección; las direcciones privadas y reservadas se responden sin hacer ninguna consulta. Una fuente que no responde deja sus campos en null.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/ip-lookup
POST https://api.nocall.io/v2/tools  {"tool":"ip-lookup","ip":"193.0.6.139"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| ip | string (1–64) | Sí | Una dirección IPv4 o IPv6, de 1 a 64 caracteres (una dirección IPv6 puede ir entre corchetes). Los nombres de host, los puertos, los prefijos como /24, los identificadores de zona como %eth0 y las direcciones IPv4 con ceros a la izquierda dan un 422 con el código invalid\_ip. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/ip-lookup' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"ip":"193.0.6.139"}'
```

```python
import json
import os
import urllib.request
import uuid

api_key = os.environ.get('NOCALL_API_KEY')
if not api_key:
    raise SystemExit('Set NOCALL_API_KEY')

request = urllib.request.Request(
    'https://api.nocall.io/v2/ip-lookup',
    method='POST',
    data=json.dumps({'ip': '193.0.6.139'}).encode(),
    headers={
        'Authorization': 'Bearer ' + api_key,
        'Content-Type': 'application/json',
        'Idempotency-Key': str(uuid.uuid4()),
    },
)
with urllib.request.urlopen(request, timeout=30) as response:
    result = json.load(response)
print(result['data']['result'], result['meta']['unitsCharged'])
```

```javascript
import { randomUUID } from 'node:crypto';

const requestId = randomUUID();
const apiKey = process.env.NOCALL_API_KEY;
if (!apiKey) throw new Error('Set NOCALL_API_KEY');

const response = await fetch('https://api.nocall.io/v2/ip-lookup', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ ip: '193.0.6.139' }),
});
const result = await response.json();
if (!response.ok) throw new Error(result.error?.code ?? 'request_failed');
console.log(result.data.result, result.meta.unitsCharged);
```

**Ejemplo de respuesta (200)**

Este es el ejemplo documentado en la referencia de la API. Las consultas usan un número ficticio, y los agregados y las respuestas de IA muestran la estructura del resultado, no datos reales.

```json
{
  "data": {
    "tool": "ip-lookup",
    "result": {
      "ip": "193.0.6.139",
      "version": 4,
      "public": true,
      "reverseDns": "www.ripe.net",
      "country": "NL",
      "network": {
        "handle": "193.0.0.0 - 193.0.7.255",
        "name": "RIPE-NCC",
        "type": "ASSIGNED PA",
        "startAddress": "193.0.0.0",
        "endAddress": "193.0.7.255",
        "cidrs": [
          "193.0.0.0/21"
        ],
        "organization": "Reseaux IP Europeens Network Coordination Centre (RIPE NCC)",
        "registered": "2003-03-17",
        "updated": "2026-03-19",
        "rir": "ripe"
      },
      "tor": false,
      "hosting": null,
      "hint": "none",
      "signals": [],
      "attention": false,
      "checks": {
        "rdap": "ok",
        "reverseDns": "ok",
        "tor": "ok"
      }
    }
  },
  "meta": {
    "requestId": "req_example",
    "unitsCharged": 1,
    "usage": {
      "periodStart": "2026-10-01",
      "unitLimit": 20,
      "unitsUsed": 3,
      "unitsRemaining": 17
    }
  }
}
```

### Campos del resultado (data.result)

| Campo | Tipo | Descripción |
| --- | --- | --- |
| ip | string | La dirección en forma canónica: una IPv6 comprimida y en minúsculas, y una dirección IPv6 con una IPv4 mapeada, como su IPv4. |
| version | 4 \| 6 | 4 o 6. |
| public | boolean | false para una dirección privada, de loopback, de enlace local, de CGNAT, de documentación u otra reservada; para ella no se consulta nada. |
| reverseDns | string \| null | El nombre de DNS inverso (PTR), en minúsculas; null cuando no lo hay, cuando el DNS no respondió en 2 s o para una dirección privada. |
| country | string \| null | País ISO 3166-1 alfa-2 que el registro tiene anotado para el bloque: dónde está registrado, no dónde está el dispositivo. null cuando el registro no publica ninguno (ARIN nunca lo hace), no respondió o para una dirección privada. |
| network | object \| null | La ficha RDAP del bloque: handle, name, type, startAddress, endAddress, cidrs (8 como máximo), organization (solo una organización, nunca el nombre de una persona), registered, updated y rir. null cuando el registro no tiene ninguna o no respondió. |
| tor | boolean \| null | Si la dirección está en la lista completa de nodos de salida del Tor Project; null cuando no se pudo leer la lista o para una dirección privada. |
| hosting | object \| null | La red de nube o de hosting a la que pertenece la dirección (asn y provider), según una tabla local (AWS, Google Cloud, Azure, OVH, Hetzner…); null cuando no está en la tabla. |
| hint | "tor" \| "hosting" \| "none" \| "private" | tor, hosting, none o private: el resumen en una palabra, como en la comprobación my-ip. |
| signals | array\<"tor\_exit" \| "hosting\_network" \| "no\_reverse\_dns" \| "private\_address"> | tor\_exit, hosting\_network, no\_reverse\_dns o private\_address. |
| attention | boolean | Si las señales incluyen tor\_exit o hosting\_network. La falta de nombre de DNS inverso, por sí sola, no lo activa. |
| checks | object | Si respondió cada fuente: rdap, reverseDns y tor son ok, not\_found, unavailable o skipped (tor nunca es not\_found). Una fuente que no responde deja sus campos en null y no hace fallar la tool. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Me dice dónde está la persona?**

No. El país es el que el registro anota para todo el bloque de direcciones, que suele ser donde está registrada la empresa que lo tiene. Un dispositivo con esa dirección puede estar en otra ciudad o en otro país, sobre todo con datos móviles, con una VPN o en la red de una empresa. ARIN, que gestiona las direcciones de Norteamérica, ni siquiera publica el país.

**¿Puedo saber quién es alguien por su IP?**

No con los registros públicos. Dicen quién es el dueño de la red, como un proveedor de internet, una empresa o un hosting, nunca qué cliente usa la dirección. Solo el proveedor sabe qué cliente la tenía en un momento dado, y solo se lo da a la policía o a un juez.

**¿Qué significa una red de nube o hosting?**

Que la dirección pertenece a un centro de datos (AWS, Google Cloud, Azure, OVH, Hetzner…). Las personas casi nunca se conectan desde uno, así que suele ser un servidor, una VPN o un proxy. Los servicios legítimos también los usan: es una pista, no una prueba de nada malo.

**¿Por qué no tiene nombre DNS inverso?**

Muchas redes no ponen nombre a todas sus direcciones, sobre todo en conexiones de casa y móviles. Que no tenga nombre no es, por sí solo, una mala señal.

**¿Consultáis mi propia IP?**

No. Esta página nunca comprueba tu conexión por su cuenta: solo consulta la dirección que escribes. Para ver tu IP pública, usa la herramienta que la muestra, entre las herramientas relacionadas de abajo.

**¿Guardáis la IP que consulto?**

No. Se usa una vez para la consulta y no se guarda. Solo anotamos que se hizo una comprobación y el tipo de red: normal, centro de datos, Tor o privada.

## Guías relacionadas

- [Comprobar el certificado SSL](comprobar-el-certificado-ssl.md)
- [¿Es fiable esta web?](es-fiable-esta-web.md)
- [¿Es real este email?](es-real-este-email.md)
