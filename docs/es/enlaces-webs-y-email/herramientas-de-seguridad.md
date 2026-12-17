# Herramientas de seguridad

> Página original: [nocall.io/es/documentacion/herramientas-de-seguridad](https://nocall.io/es/documentacion/herramientas-de-seguridad) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Solo revisa el texto y los enlaces visibles. No verifica el remitente, los adjuntos ni el contenido de la web.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/herramientas)**

## Para qué sirve

Comprueba números, mensajes y enlaces

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Texto que quieres comprobar

## Cómo usarlo

1. Comprobar correo sospechoso · Comprobar si un SMS es una estafa · Comprobar enlace o web · Formatos de teléfono · Prefijos internacionales
2. En Email pega el texto del mensaje; en Enlace, su dirección. Pulsa Comprobar y revisa las señales y el dominio real. No abre los enlaces ni autentica al remitente.
3. Introduce el número completo con su código internacional. Para un número nacional, comprueba primero el país de la edición o del selector.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://delivery.example/notice
```

## Interpretar el resultado

Señales que conviene revisar

No se ven señales claras de riesgo

## Limitaciones

> [!WARNING]
> Se comprueba en este dispositivo. El texto no se envía ni se guarda.

Solo revisa el texto y los enlaces visibles. No verifica el remitente, los adjuntos ni el contenido de la web.

Solo formatos y prefijos compatibles. No confirman la ubicación, el titular ni si el número está activo. Algunos prefijos se comparten.

## Si algo falla

Máximo 2000 caracteres. No se ha comprobado nada; acorta el texto para continuar.

Introduce un enlace HTTP o HTTPS completo, o un dominio.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

El mismo motor de reglas aplicado a un correo o mensaje pegado: atención, señales, hosts e indicadores de enlaces. Nunca da un veredicto de seguro.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/safety-tools
POST https://api.nocall.io/v2/tools  {"tool":"safety-tools","text":"URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login","mode":"email","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| text | string (1–2000) | Sí | Texto del correo o mensaje que se va a inspeccionar. |
| mode | "email" \| "message" | Sí | Si el texto es un correo o un mensaje. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/safety-tools' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"text":"URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login","mode":"email","country":"ES"}'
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
    'https://api.nocall.io/v2/safety-tools',
    method='POST',
    data=json.dumps({'text': 'URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login', 'mode': 'email', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/safety-tools', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ text: 'URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login', mode: 'email', country: 'ES' }),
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
    "tool": "safety-tools",
    "result": {
      "attention": true,
      "signals": [
        "suspicious_domain",
        "urgency",
        "brand_impersonation"
      ],
      "hosts": [
        "bbva-seguro.com"
      ],
      "linkFlags": []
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
| attention | boolean | Si el contenido merece una revisión más detenida. |
| signals | array\<string (enum, 10)> | Señales de las reglas que han coincidido. |
| hosts | array\<string> | Nombres de host encontrados en el texto. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Advertencias estructurales sobre el enlace: http, userinfo, host internacional, dirección IP o puerto no estándar. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Comprobar un enlace](comprobar-un-enlace.md)
- [¿Qué es el smishing?](../sms-y-mensajes/que-es-el-smishing.md)
- [Formatos de teléfono](../llamadas-y-numeros/formatos-de-telefono.md)
- [Códigos internacionales](../directorios/codigos-internacionales.md)
