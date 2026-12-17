# Comprobar un enlace

> Página original: [nocall.io/es/documentacion/comprobar-un-enlace](https://nocall.io/es/documentacion/comprobar-un-enlace) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Solo revisa el texto y los enlaces visibles. No verifica el remitente, los adjuntos ni el contenido de la web.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-fiable-esta-web)**

## Para qué sirve

Comprueba números, mensajes y enlaces

Solo revisa el texto y los enlaces visibles. No verifica el remitente, los adjuntos ni el contenido de la web.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Introduce un enlace HTTP o HTTPS completo, o un dominio.

## Cómo usarlo

1. Comprobar enlace o web
2. En Email pega el texto del mensaje; en Enlace, su dirección. Pulsa Comprobar y revisa las señales y el dominio real. No abre los enlaces ni autentica al remitente.
3. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://[email protected]/notice
```

## Interpretar el resultado

El texto antes de @ puede ocultar el dominio real que se muestra abajo.

Usa HTTP, sin el cifrado de HTTPS.

Revisa el dominio internacionalizado: algunos caracteres pueden parecerse.

Usa una dirección IP numérica en vez de un dominio.

No se ven señales claras de riesgo

## Limitaciones

> [!WARNING]
> Se comprueba en este dispositivo. El texto no se envía ni se guarda.

Solo revisa el texto y los enlaces visibles. No verifica el remitente, los adjuntos ni el contenido de la web.

## Si algo falla

Introduce un enlace HTTP o HTTPS completo, o un dominio.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Inspección estática de una URL: host en Unicode y en ASCII, si es un dominio oficial de una marca o de la Administración (y de quién), indicadores estructurales del enlace y señales del motor de reglas. No se descarga la URL, no se siguen redirecciones ni se consulta su reputación.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/link-check
POST https://api.nocall.io/v2/tools  {"tool":"link-check","url":"http://192.168.1.1/login","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| url | string (1–2000) | Sí | URL que se va a inspeccionar. Nunca se descarga. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/link-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"url":"http://192.168.1.1/login","country":"ES"}'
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
    'https://api.nocall.io/v2/link-check',
    method='POST',
    data=json.dumps({'url': 'http://192.168.1.1/login', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/link-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ url: 'http://192.168.1.1/login', country: 'ES' }),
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
    "tool": "link-check",
    "result": {
      "host": "192.168.1.1",
      "hostAscii": "192.168.1.1",
      "official": false,
      "brand": null,
      "hosts": [
        "192.168.1.1"
      ],
      "linkFlags": [
        "http",
        "ipAddress"
      ],
      "signals": [
        "suspicious_domain"
      ],
      "attention": true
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
| host | string | Nombre de host de la URL, en forma Unicode. |
| hostAscii | string | Nombre de host de la URL, en forma ASCII (punycode). |
| official | boolean | Si el host es un dominio oficial de una marca o de la Administración. |
| brand | string \| null | De quién es el dominio oficial del host (una marca o un organismo público), o null. |
| hosts | array\<string> | Nombres de host encontrados en el texto. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Advertencias estructurales sobre el enlace: http, userinfo, host internacional, dirección IP o puerto no estándar. |
| signals | array\<string (enum, 10)> | Señales de las reglas que han coincidido. |
| attention | boolean | Si el contenido merece una revisión más detenida. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Es real este SMS de una marca?](../sms-y-mensajes/es-real-este-sms-de-una-marca.md)
- [Herramientas de seguridad](herramientas-de-seguridad.md)
