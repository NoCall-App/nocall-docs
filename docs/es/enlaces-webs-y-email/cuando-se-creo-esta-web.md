# ¿Cuándo se creó esta web?

> Página original: [nocall.io/es/documentacion/cuándo-se-creó-esta-web](https://nocall.io/es/documentacion/cu%C3%A1ndo-se-cre%C3%B3-esta-web) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con webs de cualquier país, también con nombres con tildes o en otros alfabetos. Los datos salen del registro oficial de cada extensión (.com, .net, .org, .uk, .au y cientos más) a través de RDAP, el servicio público que sustituye al antiguo WHOIS. Algunos registros, como los de .es, .de o .it, no los publican: en ese caso te lo decimos.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-fiable-esta-web)**

## Para qué sirve

Descubre cuándo se registró el dominio de una web o de un enlace, cuándo caduca, quién es su registrador y si aparece en campañas de SMS fraudulentos. Una tienda online creada hace unos días es una señal de alarma.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Muchas webs fraudulentas solo tienen unos días o semanas: se crean para una campaña y después desaparecen. Pega el enlace de una tienda online o de un mensaje que hayas recibido y te decimos cuándo se registró su dominio, según el registro oficial de ese dominio. Nunca abrimos la web.

## Cómo usarlo

1. Pega el enlace de la web, escribe su nombre (por ejemplo, ejemplo.com) o pega una dirección de email: solo usamos el dominio.
2. Pulsa «Consultar la antigüedad». Preguntamos al registro oficial del dominio cuándo se registró y comprobamos si aparece en campañas de SMS fraudulentos.
3. Lee el resultado: la fecha de registro, cuánto tiempo hace de eso, cuándo caduca y qué significa cada señal.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://www.example.com/login
```

## Interpretar el resultado

Aparece en campañas de SMS fraudulentos: Mensajes de estafa enviados a mucha gente llevan a este dominio. Si es una tienda o una web que no conoces, no compres ni des tus datos. Si es una plataforma conocida (un acortador de enlaces, un servicio para crear webs), significa que los estafadores la usan: desconfía de ese enlace en concreto.

El dominio está suspendido: El registro o el registrador lo ha bloqueado y no funciona en internet. Suele pasar después de una denuncia por fraude o abuso. No te fíes de los mensajes que lleven a esta web.

Este registro no publica la fecha de registro: El registro de este tipo de dominio (por ejemplo, el de .es, .de o .it) no hace públicos estos datos, así que no podemos saber su antigüedad. No es una mala señal: afecta a todas las webs que terminan igual. Usa «¿Es fiable esta web?» para ver el resto de señales.

El registro no tiene este dominio: El registro oficial no tiene datos de este dominio: puede que no esté registrado, que esté mal escrito o que el registro no lo publique. Comprueba que lo has escrito bien.

Se registró hace menos de un mes: La mayoría de las webs fraudulentas tienen días o semanas. Una web tan nueva puede ser legítima (una tienda que acaba de abrir), pero no pagues ni des tus datos hasta comprobar quién está detrás.

Se registró hace menos de seis meses: Es una web bastante reciente. No tiene por qué ser una estafa, pero busca opiniones de otras personas y los datos de la empresa (nombre, dirección y teléfono) antes de comprar.

El dominio se está dando de baja: El registro lo tiene marcado para borrarlo, normalmente porque no se ha renovado. Una tienda que sigue vendiendo con un dominio así es una señal de alarma.

El registro no dice cuándo se creó: El registro tiene este dominio, pero no publica su fecha de registro, así que no podemos saber su antigüedad.

Se registró hace más de seis meses: No es una web recién creada, que es lo que usan la mayoría de las estafas. Es una buena señal, pero no una garantía: una web antigua puede cambiar de dueño o ser pirateada, así que desconfía igualmente si te piden pagos o datos de forma extraña.

Se registró hace menos de 30 días. La mayoría de las webs fraudulentas tienen días o semanas.

Se registró hace entre 30 y 179 días.

El registro caduca en menos de 30 días, o ya ha caducado. Es solo informativo: muchas webs renuevan en el último momento.

El registro o el registrador ha suspendido el dominio (client hold o server hold): no funciona en internet, algo que suele pasar tras una denuncia por abuso.

El dominio se está borrando (pending delete o periodo de recuperación).

El registro no tiene datos de este dominio ni del dominio del que forma parte: no está registrado, o el registro no lo publica.

El registro de esta extensión no publica sus datos por RDAP, el servicio público de consulta de dominios, así que no sabemos su antigüedad. No es una señal de alarma.

Hay campañas públicas de SMS fraudulentos que enlazan a este dominio o al dominio del que forma parte.

## Limitaciones

> [!WARNING]
> El registro de este tipo de dominio (por ejemplo, el de .es, .de o .it) no hace públicos estos datos, así que no podemos saber su antigüedad. No es una mala señal: afecta a todas las webs que terminan igual. Usa «¿Es fiable esta web?» para ver el resto de señales.

Solo sale de tu navegador el dominio, nunca el resto del enlace. NoCall pregunta por ese nombre al registro oficial del dominio y nunca abre la web. No guardamos el dominio: solo anotamos que se hizo una comprobación y el tipo de resultado.

## Si algo falla

Eso no parece una web pública. Prueba con algo como ejemplo.com o pega el enlace completo.

El registro del dominio no ha respondido a tiempo. Vuelve a intentarlo en unos minutos.

Has hecho muchas comprobaciones seguidas. Espera un rato y vuelve a intentarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Cuándo se registró, se modificó por última vez y caduca el dominio de un enlace, un host o una dirección de email, su registrador y su estado, según el servicio RDAP de su registro, con las campañas públicas de SMS fraudulentos que enlazan a él. Solo se envía el dominio, y solo a su registro; el enlace nunca se abre. Un registro sin RDAP (.es, .de, .it…) es un resultado normal con rdapAvailable false.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/website-age
POST https://api.nocall.io/v2/tools  {"tool":"website-age","url":"https://www.example.com/login","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| url | string (1–2000) | Sí | Un enlace, un nombre de host o una dirección de email, de 1 a 2000 caracteres. Solo se consulta su dominio y el enlace nunca se abre; website-legit además revisa el enlace tal como se pega con las reglas de enlaces del país, como link-check. Las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |
| country | string (enum, 55) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US. Se acepta igual que en las demás tools de webs, pero no cambia el resultado. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/website-age' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"url":"https://www.example.com/login","country":"ES"}'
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
    'https://api.nocall.io/v2/website-age',
    method='POST',
    data=json.dumps({'url': 'https://www.example.com/login', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/website-age', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ url: 'https://www.example.com/login', country: 'ES' }),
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
    "tool": "website-age",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "rdapAvailable": true,
      "found": true,
      "registeredDomain": "example.com",
      "registered": "1995-08-14",
      "updated": "2026-08-14",
      "expires": "2027-08-13",
      "ageDays": 11398,
      "registrar": "RESERVED-Internet Assigned Numbers Authority",
      "status": [
        "client delete prohibited",
        "client transfer prohibited",
        "client update prohibited"
      ],
      "campaigns": {
        "count": 0,
        "lastSeen": null
      },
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
| rdapAvailable | boolean | Si el registro del dominio de nivel superior publica RDAP por HTTPS. false: no se ha consultado nada y la antigüedad es desconocida, lo que no es una señal de alarma. |
| found | boolean \| null | true si el registro respondió para el dominio o para un dominio superior, false si no tiene registro de ningún nombre consultado; null si rdapAvailable es false. |
| registeredDomain | string \| null | El nombre por el que respondió el registro (el dominio o un dominio superior), en Unicode. |
| registered | string \| null | Día de registro (UTC, AAAA-MM-DD). |
| updated | string \| null | Día del último cambio que anotó el registro. |
| expires | string \| null | Día de caducidad. |
| ageDays | integer \| null | Días completos desde el registro. |
| registrar | string \| null | El nombre del registrador, tal como lo publica el registro. |
| status | array\<string> | Los valores de estado EPP tal como los publica el registro (client transfer prohibited…). |
| campaigns | object | Campañas públicas de SMS fraudulentos cuyo dominio de enlace es este dominio o su dominio registrado: cuántas son y el último día en que se vio una (lastSeen). Solo recuentos: ningún mensaje, remitente ni enlace. |
| signals | array\<"very\_new" \| "new" \| "expires\_soon" \| "on\_hold" \| "pending\_delete" \| "not\_found" \| "rdap\_not\_published" \| "scam\_campaigns"> | very\_new, new, expires\_soon, on\_hold, pending\_delete, not\_found, rdap\_not\_published o scam\_campaigns. |
| attention | boolean | Si el resultado merece una revisión: very\_new, new, on\_hold, pending\_delete, not\_found o scam\_campaigns (expires\_soon y rdap\_not\_published no cuentan). |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Por qué importa la antigüedad de una web?**

Porque las webs fraudulentas duran poco: se registran para una campaña, se anuncian en redes sociales o por SMS y desaparecen en unas semanas. Una tienda con grandes descuentos y un dominio de hace unos días es una de las señales más claras de estafa.

**¿De dónde salen las fechas?**

Del registro oficial de cada extensión (el que gestiona .com, .uk, etc.), a través de RDAP, el servicio público que sustituye al antiguo WHOIS. Solo le preguntamos por el nombre del dominio.

**¿Por qué no sale la fecha de algunos dominios?**

Porque algunos registros, como los de .es, .de o .it, no publican sus datos por RDAP. No es una mala señal ni dice nada de la web: afecta a todos los dominios de esa extensión. En ese caso, «¿Es fiable esta web?» combina el resto de señales.

**Una web antigua, ¿es siempre de fiar?**

No. Un dominio puede cambiar de dueño, caducar y volver a registrarse, y una web legítima puede ser pirateada. La antigüedad ayuda a descartar las estafas más habituales, pero no garantiza nada. Desconfía siempre de los pagos por transferencia y de las peticiones de datos inesperadas.

**¿La fecha es la de la web o la del dominio?**

La del dominio: el día en que alguien registró el nombre. La web puede haberse creado después o haber cambiado mucho desde entonces. Para una dirección como tienda.ejemplo.com, es la fecha del dominio del que forma parte (ejemplo.com).

## Guías relacionadas

- [¿Es fiable esta web?](es-fiable-esta-web.md)
- [Popularidad de un dominio](popularidad-de-un-dominio.md)
- [Comprobar un enlace](comprobar-un-enlace.md)
