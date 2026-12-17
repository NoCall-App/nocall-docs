# ¿Es real este SMS de una marca?

> Página original: [nocall.io/es/documentacion/es-real-este-sms-de-una-marca](https://nocall.io/es/documentacion/es-real-este-sms-de-una-marca) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Marcas suplantadas en España. Cada página muestra los dominios oficiales de las reglas de SMS de NoCall, los mismos que usa nuestro comprobador de SMS.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-real-este-sms)**

## Para qué sirve

Cómo distinguir un SMS real de Correos, la DGT, la Agencia Tributaria, la Seguridad Social, BBVA, Santander, CaixaBank, DHL, SEUR o Amazon de uno falso: sus direcciones web oficiales y cómo son los falsos.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Las marcas que los estafadores suplantan por SMS en España. Elige una para ver sus direcciones web oficiales, cómo son los mensajes falsos y qué hacer.

## Cómo usarlo

1. Las marcas que los estafadores suplantan por SMS en España. Elige una para ver sus direcciones web oficiales, cómo son los mensajes falsos y qué hacer.
2. Fíjate en el enlace, no en el remitente: un mensaje real solo enlaza al dominio de la propia marca. No te fíes de ninguna otra dirección, tampoco de un enlace acortado.
3. Desconfía de las prisas y de los pagos pequeños: un paquete retenido, una multa pendiente, una cuenta bloqueada o una devolución que caduca hoy son los ganchos habituales.
4. Nunca uses el enlace para comprobarlo: abre la app de la marca o escribe tú su dirección.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://delivery.example/notice
```

## Interpretar el resultado

Marcas suplantadas en España. Cada página muestra los dominios oficiales de las reglas de SMS de NoCall, los mismos que usa nuestro comprobador de SMS.

## Limitaciones

> [!WARNING]
> Los estafadores pueden hacer que un SMS muestre el nombre de una marca o el número de otra persona (spoofing), y el falso puede aparecer incluso en la misma conversación que los mensajes reales. Lo que delata a un SMS falso es adónde lleva su enlace.

Marcas suplantadas en España. Cada página muestra los dominios oficiales de las reglas de SMS de NoCall, los mismos que usa nuestro comprobador de SMS.

## Si algo falla

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Indica si un enlace pertenece realmente a la marca española que dice ser (oficial, sin confirmar, imitación, acortador, otro). sightings cuenta todas las campañas comunitarias válidas de la marca, no solo el top 10 público. Solo ES.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-brand
POST https://api.nocall.io/v2/tools  {"tool":"sms-brand","brand":"correos","link":"https://correos-envio.example.invalid/pago","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| brand | "correos" \| "dgt" \| "agencia-tributaria" \| "seguridad-social" \| "bbva" \| "santander" \| "caixabank" \| "dhl" \| "seur" \| "amazon" | Sí | Marca de la que el SMS dice proceder. |
| link | string (1–300) | Sí | Enlace o dominio del SMS. Nunca se abre. |
| country | "ES" | No (por defecto: "ES") | País de los datos. Solo se admite ES. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-brand' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"brand":"correos","link":"https://correos-envio.example.invalid/pago","country":"ES"}'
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
    'https://api.nocall.io/v2/sms-brand',
    method='POST',
    data=json.dumps({'brand': 'correos', 'link': 'https://correos-envio.example.invalid/pago', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-brand', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ brand: 'correos', link: 'https://correos-envio.example.invalid/pago', country: 'ES' }),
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
    "tool": "sms-brand",
    "result": {
      "verdict": "lookalike",
      "host": "correos-envio.example.invalid",
      "brand": {
        "slug": "correos",
        "name": "Correos",
        "category": "delivery"
      },
      "officialDomains": [
        "correos.es",
        "correos.com",
        "correosexpress.com"
      ],
      "sightings": 0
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
| verdict | "official" \| "unconfirmed" \| "lookalike" \| "shortener" \| "other" | Si el enlace pertenece realmente a la marca. |
| host | string | Nombre de host extraído del enlace. |
| brand | object | La marca comprobada: slug, nombre y categoría. |
| officialDomains | array\<string> | Los dominios oficiales de la marca. |
| sightings | integer | Campañas comunitarias válidas de la marca (formato de privacidad 2, al menos 3 observadores), no solo el top 10 público. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Por qué estas marcas?**

Son las marcas que sigue la detección de campañas de SMS de NoCall y cuyos dominios oficiales están en nuestras reglas de SMS. Añadiremos más a medida que verifiquemos sus dominios.

**¿Indicáis qué nombre de remitente usa cada marca?**

No. Nuestros datos no recogen qué nombre de remitente usa cada marca y, además, un remitente se puede falsificar. El dato que sí podemos verificar es el dominio oficial.

**Me ha llegado un SMS de una de estas marcas. ¿Qué hago?**

No pulses el enlace. Compara su dirección con los dominios oficiales de la página de esa marca, analiza el mensaje completo con nuestro comprobador de SMS y, si tienes dudas, contacta con la marca desde su app o su web.

## Guías relacionadas

- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
