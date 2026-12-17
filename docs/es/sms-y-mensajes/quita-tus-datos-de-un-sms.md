# Quita tus datos de un SMS

> Página original: [nocall.io/es/documentacion/quita-tus-datos-de-un-sms](https://nocall.io/es/documentacion/quita-tus-datos-de-un-sms) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con mensajes de cualquier país y en cualquier idioma. Quita enlaces, emails, IBAN, tarjetas con su CVV y su caducidad, teléfonos, códigos de verificación y documentos de identidad: el DNI y el NIE de España, la CURP de México, el codice fiscale de Italia y el número de la Seguridad Social británica (National Insurance). Los documentos que solo tienen cifras se quitan como números.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/quitar-datos-sms)**

## Para qué sirve

Pega un SMS o un mensaje y quita los números de tarjeta, IBAN, códigos, teléfonos, emails, enlaces y documentos de identidad antes de reenviarlo o adjuntarlo a una denuncia.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

¿Vas a reenviar un SMS sospechoso, publicarlo para avisar a otros o mandárselo a tu operador? Pégalo aquí y quitamos tus datos personales. Se hace en tu navegador: el mensaje no se envía ni se guarda.

## Cómo usarlo

1. Mensaje
2. Quitar mis datos
3. Copiar texto

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
Card 4111 1111 1111 1111, call +44 1632 960123
```

## Interpretar el resultado

Enlaces

Emails

Cuentas bancarias (IBAN)

Tarjetas

Códigos CVV

Fechas de caducidad

Documentos de identidad

Teléfonos

Códigos y números

## Limitaciones

> [!WARNING]
> Los nombres, apellidos y direcciones no se detectan: si aparecen en el mensaje, bórralos tú antes de compartirlo.

Se hace en tu navegador: el mensaje no se envía a NoCall ni se guarda.

## Si algo falla

Pega un mensaje para quitarle los datos.

El mensaje es demasiado largo: pega como máximo 2000 caracteres.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Quita los datos personales de un mensaje antes de compartirlo: enlaces, emails, IBAN, tarjetas con su CVV y su caducidad, documentos de identidad, teléfonos y códigos pasan a ser marcadores, con el número de cada tipo. No se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-redact
POST https://api.nocall.io/v2/tools  {"tool":"sms-redact","message":"BBVA: su tarjeta 4111 1111 1111 1111 ha sido bloqueada. Llame al +34 612 34 56 78 o entre en https://bbva-seguro.com/login"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| message | string (1–2000) | Sí | El mensaje que limpiar, hasta 2000 caracteres; se conservan los saltos de línea. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-redact' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"message":"BBVA: su tarjeta 4111 1111 1111 1111 ha sido bloqueada. Llame al +34 612 34 56 78 o entre en https://bbva-seguro.com/login"}'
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
    'https://api.nocall.io/v2/sms-redact',
    method='POST',
    data=json.dumps({'message': 'BBVA: su tarjeta 4111 1111 1111 1111 ha sido bloqueada. Llame al +34 612 34 56 78 o entre en https://bbva-seguro.com/login'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-redact', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ message: 'BBVA: su tarjeta 4111 1111 1111 1111 ha sido bloqueada. Llame al +34 612 34 56 78 o entre en https://bbva-seguro.com/login' }),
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
    "tool": "sms-redact",
    "result": {
      "text": "BBVA: su tarjeta [CARD] ha sido bloqueada. Llame al [PHONE] o entre en [URL]",
      "counts": {
        "url": 1,
        "email": 0,
        "iban": 0,
        "card": 1,
        "cvv": 0,
        "expiry": 0,
        "id": 0,
        "phone": 1,
        "code": 0
      },
      "total": 3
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
| text | string | El mensaje con cada dato sustituido por su marcador: \[URL\], \[EMAIL\], \[IBAN\], \[CARD\], \[CVV\], \[EXPIRY\], \[ID\], \[PHONE\] o \[CODE\]. |
| counts | object | Cuántos datos de cada tipo se han quitado: url, email, iban, card, cvv, expiry, id, phone y code. |
| total | integer | Número total de datos quitados. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Por qué quitar mis datos antes de reenviar un SMS de estafa?**

Porque el mensaje puede llevar tu nombre, tu teléfono, un código o un enlace que identifica tu cuenta. Si lo publicas o lo reenvías tal cual, otra persona podría usarlos.

**¿También se quita el enlace de la estafa?**

Sí: cualquier enlace se sustituye por \[ENLACE\]. Si quieres saber adónde lleva, compruébalo antes con la herramienta de enlaces de NoCall, sin abrirlo.

**¿Puedo usar el texto en una denuncia?**

Para avisar a otras personas o a tu operador, sí. Para denunciar ante la policía o ante tu banco guarda también el mensaje original completo, con el remitente, la fecha y la hora: es la prueba.

## Guías relacionadas

- [¿Dónde denuncio un SMS fraudulento?](donde-denuncio-un-sms-fraudulento.md)
- [¿Qué es el smishing?](que-es-el-smishing.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
