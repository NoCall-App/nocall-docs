# Comprobar si un SMS es una estafa

> Página original: [nocall.io/es/documentacion/comprobar-si-un-sms-es-una-estafa](https://nocall.io/es/documentacion/comprobar-si-un-sms-es-una-estafa) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-sms)**

## Para qué sirve

Sube una captura y te decimos si es fraude, quién se hace pasar y qué hacer.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Activa NoCall Pro para analizar con IA el remitente y el mensaje, o una captura del SMS.

## Cómo usarlo

1. Pega aquí el SMS sospechoso
2. o pega el remitente y el mensaje
3. Analizar captura de SMS
4. Analizar PRO
5. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
DHL: Último aviso. Su paquete está bloqueado. Acción requerida en https://paquete.example
```

## Interpretar el resultado

Sospechoso

Seguro

Revisar

Sin datos

Confianza

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Limitaciones

> [!WARNING]
> Solo al pulsar el botón, el remitente y el mensaje se envían de forma segura para su análisis remoto. Sin acceso al buzón ni acciones automáticas.

Solo se envía la captura que elijas para este análisis y NoCall no la guarda.

Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

## Si algo falla

Escribe el mensaje o añade una captura.

No hemos podido leer la imagen. Prueba con otra captura (JPG, PNG o WebP).

La captura es demasiado grande. Prueba con una más pequeña.

Tu sesión ha expirado. Inicia sesión de nuevo.

Demasiadas solicitudes. Intenta más tarde.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

> [!NOTE]
> El mensaje lo analiza una IA. Al modelo solo llegan el texto ya ocultado (sin números de teléfono, direcciones de correo ni datos de tarjeta o bancarios), las características derivadas de él, el tipo de remitente, el país opcional y el idioma, y las llamadas a la API nunca se suman a los datos de campañas de la comunidad. La IA está limitada a 20 llamadas por minuto, 5 de ellas por cuenta; si está ocupada, la respuesta es 429 ai\_busy, que no se cobra.

Análisis con IA de un SMS: allow o suspicious, con la confianza del modelo en ese veredicto (0–100) y un motivo breve. Al modelo solo llegan el texto ocultado, las características derivadas de él, el tipo de remitente, el país opcional y el idioma.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-check
POST https://api.nocall.io/v2/tools  {"tool":"sms-check","message":"Your parcel is held. Pay the fee at https://example.invalid/pay","sender":"Correos","language":"en","country":"GB"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| message | string (1–4000) | Sí | Texto del SMS que se analiza. Los números de teléfono, las direcciones de correo y los datos de tarjeta y bancarios se ocultan antes de que la IA lo vea. |
| sender | string (≤120) | No | Nombre o número del remitente que aparece en el SMS. A la IA solo llega su tipo (nombre de marca, número corto, número…). |
| language | string (enum, 33) | No (por defecto: "en") | Idioma del motivo. |
| country | string (enum, 55) | No | País donde se recibió el SMS, que se indica en el análisis de la IA. Opcional: sin él, el país es desconocido. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"message":"Your parcel is held. Pay the fee at https://example.invalid/pay","sender":"Correos","language":"en","country":"GB"}'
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
    'https://api.nocall.io/v2/sms-check',
    method='POST',
    data=json.dumps({'message': 'Your parcel is held. Pay the fee at https://example.invalid/pay', 'sender': 'Correos', 'language': 'en', 'country': 'GB'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ message: 'Your parcel is held. Pay the fee at https://example.invalid/pay', sender: 'Correos', language: 'en', country: 'GB' }),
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
    "tool": "sms-check",
    "result": {
      "verdict": "suspicious",
      "confidence": 80,
      "reason": "Unexpected payment request with a link."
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
| verdict | "allow" \| "suspicious" | Veredicto del análisis con IA. |
| confidence | integer (0–100) | La confianza del modelo en el veredicto, de 0 a 100. |
| reason | string (≤160) | Motivo breve del veredicto, de hasta 160 caracteres. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Qué es el smishing?](que-es-el-smishing.md)
- [¿Dónde denuncio un SMS fraudulento?](donde-denuncio-un-sms-fraudulento.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
