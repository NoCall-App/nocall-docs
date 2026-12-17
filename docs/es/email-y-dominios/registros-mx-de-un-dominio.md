# Registros MX de un dominio

> Página original: [nocall.io/es/documentacion/registros-mx-de-un-dominio](https://nocall.io/es/documentacion/registros-mx-de-un-dominio) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con dominios de cualquier país, también con nombres con tildes o en otros alfabetos. Reconocemos el proveedor de los grandes servicios de email (Google, Microsoft 365, Yahoo, iCloud, Zoho, Proton, Fastmail, GMX, IONOS, OVHcloud, Yandex, Mail.ru, QQ, NetEase y Naver), de Amazon SES y de los principales filtros de seguridad de correo (Mimecast, Proofpoint, Barracuda y Cisco).

**[Abrir la herramienta en nocall.io](https://nocall.io/es/registros-mx)**

## Para qué sirve

Comprueba si un dominio recibe email, sus servidores MX por orden de prioridad y qué proveedor los gestiona: Google, Microsoft 365, Zoho, Proton y otros.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Todo dominio que recibe email publica en el DNS sus servidores de correo, en los registros MX. Escribe un dominio, una dirección de email o un enlace y te decimos si puede recibir correo, qué servidores lo atienden y quién los gestiona. Solo leemos el DNS público.

## Cómo usarlo

1. Escribe un dominio como ejemplo.com, o pega una dirección de email o un enlace: solo usamos su dominio.
2. Pulsa «Consultar MX». Leemos los registros MX del dominio en el DNS público y comprobamos que cada servidor tenga dirección.
3. Lee el resultado: si el dominio recibe email, sus servidores en el orden en que se prueban y el proveedor que hay detrás.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
example.com
```

## Interpretar el resultado

Este dominio recibe email: Publica sus servidores de correo en el DNS, así que un mensaje enviado a una dirección de este dominio tiene adónde llegar.

Recibe email, pero algo falla: Publica servidores de correo, pero al menos uno está mal configurado y algunos mensajes pueden retrasarse o perderse.

Este dominio no recibe email: No publica servidores de correo, o declara que no acepta email. Un mensaje enviado a una dirección de este dominio no llegará.

Este dominio no existe: No está registrado o no tiene DNS. Nadie puede recibir correo en él, así que desconfía de un mensaje que diga venir de aquí.

Primero se prueban los servidores con el número de prioridad más bajo; los demás son de respaldo.

## Limitaciones

> [!WARNING]
> Leemos los registros DNS públicos del dominio. Si escribes una dirección de email o un enlace, solo sale de tu navegador su dominio. No guardamos el dominio que consultas.

## Si algo falla

Eso no parece un dominio público. Prueba con algo como ejemplo.com.

El DNS no ha respondido a tiempo. Vuelve a intentarlo en unos segundos.

Has hecho muchas comprobaciones seguidas. Espera un minuto y vuelve a probar.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Si un dominio recibe email: sus servidores MX por orden de prioridad, si cada uno tiene dirección, un MX nulo o implícito y el proveedor que los gestiona (google, microsoft, zoho, proton, amazon\_ses y otros). Acepta un dominio, una dirección de email o un enlace. Solo DNS público; no se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/mx-lookup
POST https://api.nocall.io/v2/tools  {"tool":"mx-lookup","domain":"example.com"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| domain | string (1–320) | Sí | Un dominio, o una dirección de email o un enlace del que se usa el dominio, hasta 320 caracteres. Solo nombres públicos: las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/mx-lookup' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"domain":"example.com"}'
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
    'https://api.nocall.io/v2/mx-lookup',
    method='POST',
    data=json.dumps({'domain': 'example.com'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/mx-lookup', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ domain: 'example.com' }),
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
    "tool": "mx-lookup",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "found": true,
      "records": [
        {
          "priority": 1,
          "host": "aspmx.l.google.com"
        },
        {
          "priority": 5,
          "host": "alt1.aspmx.l.google.com"
        }
      ],
      "nullMx": false,
      "implicitMx": false,
      "acceptsMail": true,
      "provider": "google",
      "signals": [],
      "attention": false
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
| domain | string | El dominio en Unicode. |
| domainAscii | string | El mismo dominio en ASCII (punycode), tal como lo ve el DNS. |
| found | boolean | Si el dominio existe en el DNS. false sigue siendo un resultado completo. |
| records | array\<object> | Los servidores MX como priority y host, primero el valor de prioridad más bajo (el que se prueba antes). Vacío con un MX nulo. |
| nullMx | boolean | Si el dominio publica «MX 0 .» (RFC 7505): no recibe email. |
| implicitMx | boolean | No tiene registro MX, pero el dominio tiene dirección, así que el correo se entrega ahí (RFC 5321). |
| acceptsMail | boolean | Si el dominio puede recibir email: servidores MX o un MX implícito, y ningún MX nulo. |
| provider | string (enum, 20) \| null | Quién gestiona los servidores de correo, según sus nombres: google, microsoft, yahoo, icloud, zoho, proton, fastmail, gmx, ionos, ovh, yandex, mailru, qq, netease, naver, mimecast, proofpoint, barracuda, cisco o amazon\_ses; null si no se reconoce. |
| signals | array\<"domain\_not\_found" \| "no\_mx" \| "null\_mx" \| "implicit\_mx" \| "single\_mx" \| "mx\_without\_address" \| "mx\_ip\_literal"> | domain\_not\_found, no\_mx, null\_mx, implicit\_mx, single\_mx, mx\_without\_address o mx\_ip\_literal. |
| attention | boolean | Si el resultado merece una revisión: el dominio no recibe email o hay un servidor mal configurado. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es un registro MX?**

Es el registro DNS que indica a otros servidores dónde entregar el correo de un dominio. Un dominio puede tener varios, cada uno con una prioridad: primero se prueba el número más bajo y los demás son de respaldo.

**¿Qué pasa si un dominio no tiene registros MX?**

Normalmente, que no recibe email. Algunos servidores prueban igualmente la dirección del propio dominio, algo que funciona pero es raro en un dominio que use el correo de verdad. Un dominio también puede publicar un «MX nulo» para decir que no acepta ningún email.

**¿Puedo saber quién gestiona el correo de una empresa?**

Muchas veces sí: los nombres de los servidores MX delatan al proveedor (Google, Microsoft 365, Zoho…) o al servicio de seguridad que filtra el correo antes de que llegue. Es información pública que cualquiera puede consultar.

**¿Me dice si existe una dirección de email?**

No. Te dice si el dominio recibe email. Si existe un buzón concreto solo lo sabe su servidor de correo, y no le preguntamos. Para revisar cómo está escrita una dirección, su dominio y su tipo, usa «¿Existe este email?».

## Guías relacionadas

- [Comprobar SPF](comprobar-spf.md)
- [Comprobar DMARC](comprobar-dmarc.md)
- [¿Existe este email?](existe-este-email.md)
