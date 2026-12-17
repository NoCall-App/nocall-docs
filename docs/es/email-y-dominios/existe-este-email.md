# ¿Existe este email?

> Página original: [nocall.io/es/documentacion/existe-este-email](https://nocall.io/es/documentacion/existe-este-email) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con direcciones de cualquier país, también con dominios con tildes o en otros alfabetos. Los dominios desechables salen de una lista abierta con miles de servicios de email de usar y tirar; los de correo gratuito incluyen los grandes proveedores internacionales y nacionales.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/verificar-email)**

## Para qué sirve

Comprueba un email sin escribirle: sintaxis, si el dominio existe y recibe correo, y si es desechable, de función o gratuito.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Antes de escribir a una dirección o de fiarte de ella, compruébala aquí. Revisamos cómo está escrita y su dominio: si existe, si recibe email y qué tipo de dirección es. No podemos saber si el buzón en sí existe, porque nunca contactamos con su servidor de correo, y no guardamos la dirección.

## Cómo usarlo

1. Escribe o pega la dirección de email que quieres comprobar.
2. Pulsa «Comprobar la dirección». Revisamos cómo está escrita y buscamos su dominio en el DNS público.
3. Lee el resultado y las señales. Si te sugerimos otro dominio (por ejemplo gmail.com en vez de gmial.com), confirma la dirección con quien te la dio.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
[email protected]
```

## Interpretar el resultado

Esta dirección de email no es válida: No tiene la forma de una dirección: le falta la @ o el dominio, o lleva caracteres que una dirección no puede usar.

El dominio de esta dirección no existe: Nadie puede recibir correo en él. Si alguien te ha dado esta dirección, puede que la haya escrito mal.

El dominio no recibe email: Existe, pero no tiene servidores de correo o declara que no acepta email. Un mensaje a esta dirección no llegará.

El dominio recibe email: La dirección está bien escrita y su dominio tiene servidores de correo. No podemos confirmar que exista este buzón concreto, solo que el dominio puede recibir email.

La dirección no está escrita como debe escribirse una dirección de email.

El dominio no existe en el DNS.

El dominio declara que no recibe ningún email («MX nulo»).

El dominio no tiene servidores de correo.

El dominio no tiene registros MX, así que el correo va a su propia dirección. Funciona, pero es raro.

Es un servicio de email desechable: estas direcciones duran minutos u horas y se suelen usar para registrarse sin dar una dirección real.

Es una dirección de función (info@, soporte@, noreply@…) que pertenece a un equipo o a un servicio, no a una persona.

Es un servicio de correo gratuito (Gmail, Outlook, Yahoo…). Cualquiera puede abrir una cuenta, así que un banco o una empresa no suelen escribirte desde ahí.

El dominio se parece mucho al de un proveedor conocido, así que puede que la dirección esté mal escrita.

## Limitaciones

> [!WARNING]
> No comprobamos si existe este buzón concreto: para eso habría que contactar con su servidor de correo, y nunca lo hacemos. La dirección no se guarda.

La dirección se envía al servidor de NoCall solo para buscar su dominio en el DNS público, y no se guarda. Nunca contactamos con su servidor de correo.

## Si algo falla

Eso no parece una dirección de email. Revisa que tenga una @ y un dominio.

El DNS no ha respondido a tiempo. Vuelve a intentarlo en unos segundos.

Has hecho muchas comprobaciones seguidas. Espera un minuto y vuelve a probar.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Lo que se puede saber de una dirección de email sin contactar con su servidor de correo: la sintaxis, si el dominio existe y recibe email, su proveedor y si es desechable, de función o de correo gratuito, con una sugerencia si el dominio del proveedor parece mal escrito. El buzón en sí no se comprueba, y la dirección nunca se guarda ni se devuelve.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/email-verify
POST https://api.nocall.io/v2/tools  {"tool":"email-verify","email":"[email protected]"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| email | string (3–320) | Sí | La dirección que comprobar, hasta 320 caracteres. Solo se consulta su dominio; la dirección nunca se guarda ni se devuelve. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/email-verify' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"email":"[email protected]"}'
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
    'https://api.nocall.io/v2/email-verify',
    method='POST',
    data=json.dumps({'email': '[email protected]'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/email-verify', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ email: '[email protected]' }),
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
    "tool": "email-verify",
    "result": {
      "domain": "outlok.com",
      "domainAscii": "outlok.com",
      "status": "domain_not_found",
      "syntaxValid": true,
      "acceptsMail": false,
      "mx": {
        "count": 0,
        "provider": null,
        "implicit": false,
        "nullMx": false
      },
      "disposable": false,
      "role": false,
      "freeMail": false,
      "suggestion": "outlook.com",
      "signals": [
        "domain_not_found",
        "typo_domain"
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
| domain | string \| null | El dominio de la dirección en Unicode; null si la dirección no se puede leer. |
| domainAscii | string \| null | El mismo dominio en ASCII (punycode), o null. |
| status | "invalid" \| "domain\_not\_found" \| "no\_mail" \| "accepts\_mail" | invalid, domain\_not\_found, no\_mail o accepts\_mail. accepts\_mail significa que el dominio recibe email, no que exista este buzón. |
| syntaxValid | boolean | Si la dirección está escrita como debe escribirse una dirección. |
| acceptsMail | boolean | Si el dominio recibe email. |
| mx | object | El MX del dominio: count, provider, implicit (sin MX, el correo va a su dirección) y nullMx. |
| disposable | boolean | Si el dominio (o uno superior) está en la lista abierta de servicios de email desechable. |
| role | boolean | Si es un buzón de función (info@, support@, noreply@…), no de una persona. |
| freeMail | boolean | Si el dominio es un proveedor de correo personal gratuito (gmail.com, outlook.com…). |
| suggestion | string \| null | El dominio del proveedor al que probablemente se quería escribir (gmial.com → gmail.com), o null. |
| signals | array\<string (enum, 9)> | syntax\_error, domain\_not\_found, null\_mx, no\_mx, implicit\_mx, disposable\_domain, role\_address, free\_mail o typo\_domain. |
| attention | boolean | Si el resultado merece una revisión: el dominio no recibe email, o la dirección es desechable o probablemente está mal escrita. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Se puede saber si el buzón existe?**

No, y ningún servicio puede hacerlo de forma fiable: la única forma es preguntar al servidor de correo del dominio, muchos servidores responden que sí a cualquier dirección y las consultas repetidas acaban bloqueadas. Comprobamos todo lo que se puede saber sin contactar con él.

**¿Qué es una dirección desechable?**

Un buzón que funciona durante minutos u horas y que se usa para registrarse en algún sitio sin dar una dirección real. Si un cliente o un contacto te da una, no podrás escribirle más adelante.

**¿Qué es una dirección de función?**

Una que pertenece a una función y no a una persona: info@, soporte@, ventas@, noreply@. Puede leerla mucha gente, o nadie en el caso de noreply@.

**¿Se guarda la dirección que compruebo?**

No. Se usa una vez para buscar su dominio en el DNS y no se guarda en ningún sitio. Solo anotamos que se hizo una comprobación y el tipo de resultado (por ejemplo, «el dominio recibe email»), sin la dirección.

## Guías relacionadas

- [Registros MX de un dominio](registros-mx-de-un-dominio.md)
- [¿Es real este email?](../enlaces-webs-y-email/es-real-este-email.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
