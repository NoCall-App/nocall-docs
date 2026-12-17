# ¿Es seguro este código QR?

> Página original: [nocall.io/es/documentacion/es-seguro-este-código-qr](https://nocall.io/es/documentacion/es-seguro-este-c%C3%B3digo-qr) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Lee códigos QR de cualquier país: enlaces, teléfonos, SMS, emails, redes wifi, contactos, eventos, ubicaciones, criptomonedas y pagos (transferencias SEPA, QR-factura suiza, UPI, Pix, PromptPay, PayNow, QRIS, DuitNow, FPS y otros códigos EMV). Los enlaces se revisan con las reglas de NoCall de esta edición y los teléfonos, con los planes de numeración publicados.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-codigo-qr)**

## Para qué sirve

Elige una foto o una captura de un código QR y descubre qué hace de verdad: abrir una web, llamar, enviar un SMS, conectarte a una wifi o preparar un pago, antes de escanearlo con tu móvil.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Los códigos QR falsos aparecen en parquímetros, cartas, multas, emails y carteles. Elige una foto o una captura del código: lo leemos en tu navegador, sin subir la imagen, y te decimos qué hace antes de que lo abras.

## Cómo usarlo

1. Elegir o hacer una foto
2. ¿Ya tienes el contenido del código? Pégalo aquí
3. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://parking.example/pay
```

## Interpretar el resultado

No lo abras: El código tiene señales de estafa. Si lo encontraste en un parquímetro, una carta o un cartel, paga o entra desde la app o la web oficial, escribiendo tú la dirección.

Compruébalo antes de confirmar nada: No vemos una estafa clara, pero el código hace algo que conviene revisar antes de confirmarlo en tu móvil.

No vemos señales de peligro: Eso no garantiza que sea legítimo. Comprueba que la dirección o el destino son los que esperas antes de confirmar nada.

## Limitaciones

> [!WARNING]
> El código se lee y se revisa en tu navegador: la imagen no se sube. Si lleva números de teléfono, solo esos números se consultan en el servidor de NoCall para saber de qué tipo son, y no se guardan.

No abrimos el enlace: solo lo revisamos.

## Si algo falla

No encontramos ningún código QR en la imagen. Prueba con una foto más cerca, enfocada y sin reflejos.

No se ha podido abrir la imagen. Prueba con una foto en JPG o PNG.

El contenido del código es demasiado largo para comprobarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Qué hace de verdad un código QR descodificado: abre un enlace (revisado con las reglas del país), llama o escribe a un número, redacta un email, conecta a una wifi, guarda un contacto o pide un pago (SEPA, QR-factura suiza, UPI, Pix y otros códigos EMVCo, con comprobación del IBAN y de la suma de control) o criptomonedas. El enlace nunca se abre.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/qr-check
POST https://api.nocall.io/v2/tools  {"tool":"qr-check","payload":"BCD\n002\n1\nSCT\n\nAparcamientos Ejemplo SL\nES9121000418450200051332\nEUR49.90\n\n\nMulta de aparcamiento 4471","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| payload | string (1–4296) | Sí | El texto descodificado del código QR, hasta 4296 caracteres. Descodifica la imagen por tu lado. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/qr-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"payload":"BCD\n002\n1\nSCT\n\nAparcamientos Ejemplo SL\nES9121000418450200051332\nEUR49.90\n\n\nMulta de aparcamiento 4471","country":"ES"}'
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
    'https://api.nocall.io/v2/qr-check',
    method='POST',
    data=json.dumps({'payload': 'BCD\n002\n1\nSCT\n\nAparcamientos Ejemplo SL\nES9121000418450200051332\nEUR49.90\n\n\nMulta de aparcamiento 4471', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/qr-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ payload: 'BCD\n002\n1\nSCT\n\nAparcamientos Ejemplo SL\nES9121000418450200051332\nEUR49.90\n\n\nMulta de aparcamiento 4471', country: 'ES' }),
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
    "tool": "qr-check",
    "result": {
      "payload": {
        "type": "payment",
        "scheme": "epc",
        "payee": "Aparcamientos Ejemplo SL",
        "account": "ES9121000418450200051332",
        "accountValid": true,
        "amount": "49.90",
        "currency": "EUR",
        "reference": "Multa de aparcamiento 4471",
        "country": "ES",
        "city": null,
        "crcValid": null
      },
      "signals": [
        "payment_request",
        "amount_prefilled"
      ],
      "attention": true,
      "hosts": [],
      "linkFlags": [],
      "link": null,
      "numbers": []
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
| payload | object | Lo que hace el código: su tipo (url, phone, sms, email, wifi, contact, event, geo, payment, crypto, other\_link o text) y los campos de ese tipo. Nunca se devuelve la contraseña de una wifi. |
| signals | array\<string (enum, 26)> | Las señales propias del código (payment\_request, crypto\_request, open\_wifi, call\_forwarding, premium\_number…) más las de las reglas de enlaces y textos. |
| attention | boolean | Si el contenido merece una revisión más detenida. |
| hosts | array\<string> | Nombres de host encontrados en el texto. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Advertencias estructurales sobre el enlace: http, userinfo, host internacional, dirección IP o puerto no estándar. |
| link | object \| null | El enlace revisado de un código url (host, host ASCII, oficial, marca y puerto), o null. |
| numbers | array\<object> | Los números a los que el código llama, escribe, guarda o desvía las llamadas, con su categoría y su riesgo de premium-rate. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es el quishing?**

Es el phishing con códigos QR: pegan un código falso encima del real en un parquímetro o un cargador, o lo envían en una carta o un email, para llevarte a una web que roba tus datos o a un pago que no debías hacer.

**¿Puedo recibir dinero escaneando un código QR?**

No. Un código de pago (una transferencia, UPI, Pix u otros) sirve siempre para pagar. Si alguien te pide escanear un código para «recibir» un reembolso o un premio, es una estafa.

**¿Es peligroso solo escanear un código?**

Escanearlo solo lee el texto: el peligro llega al abrir el enlace, conectarte a la wifi o confirmar el pago. Por eso conviene comprobarlo antes, aquí o mirando la dirección que muestra la cámara antes de tocarla.

## Guías relacionadas

- [Comprobar un enlace](comprobar-un-enlace.md)
- [¿Qué es el smishing?](../sms-y-mensajes/que-es-el-smishing.md)
- [Herramientas de seguridad](herramientas-de-seguridad.md)
