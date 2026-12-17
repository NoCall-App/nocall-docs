# ¿Qué es el smishing?

> Página original: [nocall.io/es/documentacion/qué-es-el-smishing](https://nocall.io/es/documentacion/qu%C3%A9-es-el-smishing) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/herramientas?tool=sms)**

## Para qué sirve

El smishing es un intento de engaño por SMS que suplanta una entidad para conseguir dinero, datos o códigos. Revisa el remitente, el texto y el dominio antes de actuar; confirma cualquier petición por un canal oficial que ya conozcas.

Pega el mensaje que has recibido y te decimos al instante si tiene las señales típicas del smishing: enlaces acortados, dominios que imitan a bancos o a Correos, y mensajes de urgencia.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Incluye el mensaje completo. No hace falta abrir los enlaces ni compartir códigos personales.

## Cómo usarlo

1. Incluye el mensaje completo. No hace falta abrir los enlaces ni compartir códigos personales.
2. Comprobar SMS
3. No compartas contraseñas, PIN ni códigos de verificación a partir de un SMS.
4. Mira el dominio real del enlace: "bbva-seguridad.com" no es "bbva.es".
5. La urgencia ("último aviso", "cuenta bloqueada") es la herramienta favorita de los estafadores.
6. Ante la duda, entra tú mismo en la web o app oficial en lugar de pulsar el enlace.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
DHL: Último aviso. Su paquete está bloqueado. Acción requerida en https://paquete.example
```

## Interpretar el resultado

No pulses el enlace, no respondas y no des datos. Bórralo y, si dudas, contacta con la empresa por su web o teléfono oficial.

Tiene algunas señales de estafa. No abras el enlace; comprueba la información directamente en la web o app oficial.

Se muestran solo los dominios, sin enlaces activos. Un dominio conocido no garantiza que el mensaje sea auténtico.

## Limitaciones

> [!WARNING]
> El análisis se hace en tu navegador: el texto del mensaje no se envía a ningún servidor.

Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

## Si algo falla

Pega el texto del SMS para comprobarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Comprobación de un SMS con el motor de reglas local: estafa, sospechoso o probablemente seguro, con la puntuación entera que lo explica (4 o más estafa, 2–3 sospechoso, 0–1 probablemente seguro), señales, hosts, indicadores del enlace y la marca mencionada con su id de sms-brand.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/smishing
POST https://api.nocall.io/v2/tools  {"tool":"smishing","message":"CORREOS: su paquete está retenido. Pague urgente las tasas en https://correos-entrega.info/pago","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| message | string (1–2000) | Sí | Texto del SMS que se va a comprobar. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/smishing' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"message":"CORREOS: su paquete está retenido. Pague urgente las tasas en https://correos-entrega.info/pago","country":"ES"}'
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
    'https://api.nocall.io/v2/smishing',
    method='POST',
    data=json.dumps({'message': 'CORREOS: su paquete está retenido. Pague urgente las tasas en https://correos-entrega.info/pago', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/smishing', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ message: 'CORREOS: su paquete está retenido. Pague urgente las tasas en https://correos-entrega.info/pago', country: 'ES' }),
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
    "tool": "smishing",
    "result": {
      "verdict": "scam",
      "score": 9,
      "attention": true,
      "signals": [
        "suspicious_domain",
        "risky_tld",
        "urgency",
        "brand_impersonation",
        "delivery_lure"
      ],
      "hosts": [
        "correos-entrega.info"
      ],
      "linkFlags": [],
      "brand": "correos",
      "brandSlug": "correos"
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
| verdict | "scam" \| "suspicious" \| "likely\_safe" | Veredicto de las reglas locales. |
| score | integer | Puntuación entera de las reglas: 4 o más es estafa, 2–3 sospechoso y 0–1 probablemente seguro. |
| attention | boolean | Si el contenido merece una revisión más detenida. |
| signals | array\<string (enum, 10)> | Señales de las reglas que han coincidido. |
| hosts | array\<string> | Nombres de host encontrados en el texto. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Advertencias estructurales sobre el enlace: http, userinfo, host internacional, dirección IP o puerto no estándar. |
| brand | string \| null | Marca mencionada en el mensaje, o null. |
| brandSlug | string (enum, 10) \| null | El id de sms-brand de la marca mencionada, o null. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Me piden el código que me llegó por SMS?](me-piden-el-codigo-que-me-llego-por-sms.md)
- [¿Dónde denuncio un SMS fraudulento?](donde-denuncio-un-sms-fraudulento.md)
- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
