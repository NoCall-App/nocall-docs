# ¿Es fiable esta web?

> Página original: [nocall.io/es/documentacion/es-fiable-esta-web](https://nocall.io/es/documentacion/es-fiable-esta-web) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con webs de cualquier país. Las reglas de enlaces son las de tu edición de NoCall, con las mismas marcas, dominios oficiales y acortadores que «Comprobar un enlace». La antigüedad sale del registro oficial de cada dominio (algunos, como los de .es, .de o .it, no la publican); la popularidad, del Majestic Million, y las campañas, de los SMS fraudulentos que han visto varios usuarios de NoCall.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-fiable-esta-web)**

## Para qué sirve

Comprueba una web antes de comprar o de dar tus datos: si imita a una marca, cuándo se creó, si es conocida y si aparece en campañas de SMS fraudulentos. Te decimos lo que hemos encontrado, sin prometer que sea segura.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

¿Has encontrado una tienda con precios increíbles o te ha llegado un enlace por SMS? Pégalo aquí antes de comprar o de escribir tus datos. Revisamos el enlace con las reglas de tu país, cuándo se registró su dominio, si es una web conocida y si aparece en campañas de estafa. Nunca abrimos la web.

## Cómo usarlo

1. Copia el enlace de la tienda o del mensaje y pégalo, o escribe el nombre de la web (por ejemplo, ejemplo.com).
2. Pulsa «Comprobar la web». Revisamos el enlace con las reglas de tu país, preguntamos al registro del dominio cuándo se creó y miramos si es una web conocida y si aparece en campañas de SMS fraudulentos.
3. Lee el resultado y lo que hemos comprobado. Si hay señales de alarma, no compres ni des tus datos; si no las hay, sigue los consejos antes de pagar.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://[email protected]/login
```

## Interpretar el resultado

Aparece en campañas de estafa: Mensajes de estafa enviados a mucha gente llevan a esta web, y no es una web conocida. No compres, no escribas tus datos y no pulses enlaces que lleven a ella. Si ya has pagado o dado tus datos, llama a tu banco cuanto antes.

Tiene señales de alarma: Hemos encontrado al menos una señal típica de las estafas: algo raro en el enlace (imita a una marca, usa un acortador u oculta la web real), un dominio de hace menos de un mes o suspendido, o mensajes de estafa que llevan a él. No compres ni des tus datos sin comprobarlo por otra vía.

Ve con cuidado: No hemos visto señales claras de estafa, pero la web es reciente, o no sabemos su antigüedad y no es una web conocida. Puede ser legítima: comprueba quién está detrás antes de pagar.

No hemos encontrado señales de alarma: Ninguna de las comprobaciones ha dado una señal de estafa. Eso no garantiza que la web sea segura: una estafa nueva puede no tener historial y una web conocida puede ser pirateada. Sigue los consejos de abajo antes de pagar.

Ni el dominio ni el dominio del que forma parte están en el Majestic Million. Es lo normal en la mayoría de las webs legítimas; importa cuando no sabemos su antigüedad o si la web dice ser una gran marca.

El enlace empieza por http://, no por https://, así que lo que escribas no va cifrado. Las tiendas y los bancos de verdad usan https.

El enlace lleva un texto antes de una @ que oculta adónde lleva de verdad: la web que abre es el dominio que ves arriba, no el nombre que va antes de la @.

El dominio tiene tildes o letras de otros alfabetos: comprueba que no imite a una web conocida, porque algunas letras se ven iguales.

El enlace lleva a una dirección IP numérica en vez de al nombre de una web, algo que no hacen las tiendas ni los bancos de verdad.

El enlace indica un puerto poco habitual (un número detrás del dominio), algo que las webs normales casi nunca usan.

## Limitaciones

> [!WARNING]
> Ninguna de las comprobaciones ha dado una señal de estafa. Eso no garantiza que la web sea segura: una estafa nueva puede no tener historial y una web conocida puede ser pirateada. Sigue los consejos de abajo antes de pagar.

El enlace se envía al servidor de NoCall para revisarlo con las reglas de tu país, y nunca lo abrimos; si pegas una dirección de email, solo se envía su dominio. Al registro del dominio solo le llega el nombre del dominio. No guardamos el enlace: solo anotamos que se hizo una comprobación y el veredicto.

Escribe tú la dirección de la tienda o búscala, en vez de pulsar el enlace de un mensaje o de un anuncio.

Busca opiniones de otras personas y los datos reales de la empresa: nombre, dirección y teléfono.

Paga con tarjeta o con un método que te proteja, y desconfía si solo aceptan transferencias, tarjetas regalo o criptomonedas.

Si los precios parecen demasiado buenos para ser verdad, probablemente no lo son.

## Si algo falla

Eso no parece una web pública. Prueba con algo como ejemplo.com o pega el enlace completo.

No podemos leer ese enlace. Comprueba que empieza por http:// o https:// y que no tiene espacios.

Has hecho muchas comprobaciones seguidas. Espera un rato y vuelve a intentarlo.

No hemos podido hacer la comprobación. Revisa tu conexión y vuelve a intentarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

¿Es fiable esta web? Las reglas de enlaces del país, la antigüedad del dominio, su popularidad y las campañas públicas de SMS fraudulentos, combinadas en reported\_scam, warning, caution o no\_red\_flags, con las señales que lo explican. Nunca da un veredicto de seguridad: no\_red\_flags no es una garantía.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/website-legit
POST https://api.nocall.io/v2/tools  {"tool":"website-legit","url":"https://[email protected]/login","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| url | string (1–2000) | Sí | Un enlace, un nombre de host o una dirección de email, de 1 a 2000 caracteres. Solo se consulta su dominio y el enlace nunca se abre; website-legit además revisa el enlace tal como se pega con las reglas de enlaces del país, como link-check. Las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/website-legit' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"url":"https://[email protected]/login","country":"ES"}'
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
    'https://api.nocall.io/v2/website-legit',
    method='POST',
    data=json.dumps({'url': 'https://[email protected]/login', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/website-legit', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ url: 'https://[email protected]/login', country: 'ES' }),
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
    "tool": "website-legit",
    "result": {
      "domain": "example.net",
      "domainAscii": "example.net",
      "verdict": "warning",
      "official": false,
      "brand": null,
      "ageDays": 11381,
      "registered": "1995-08-31",
      "ranked": false,
      "rank": null,
      "campaigns": {
        "count": 0,
        "lastSeen": null
      },
      "signals": [
        "not_ranked"
      ],
      "linkFlags": [
        "userinfo"
      ],
      "attention": true,
      "checks": {
        "age": "ok",
        "popularity": "ok"
      }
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
| verdict | "reported\_scam" \| "warning" \| "caution" \| "no\_red\_flags" | reported\_scam, warning, caution o no\_red\_flags. Nunca es un veredicto de seguridad: no\_red\_flags no es una garantía. |
| official | boolean | Si el host es un dominio oficial de una marca o de la Administración. |
| brand | string \| null | Id de la marca del dominio oficial, o null. |
| ageDays | integer \| null | Días completos desde el registro (website-age); null si se desconoce. |
| registered | string \| null | Día de registro (UTC); null si se desconoce. |
| ranked | boolean \| null | Si el dominio o un dominio superior está en el Majestic Million; null si no se pudo leer la lista. |
| rank | integer \| null | Su puesto en el Majestic Million, o null. |
| campaigns | object | Campañas públicas de SMS fraudulentos que enlazan al dominio o a su dominio registrado: count y lastSeen. |
| signals | array\<string (enum, 19)> | Los códigos de las reglas de enlaces (como en link-check), las señales de website-age y not\_ranked. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Advertencias estructurales sobre el enlace: http, userinfo, host internacional, dirección IP o puerto no estándar. |
| attention | boolean | Si el veredicto no es no\_red\_flags. |
| checks | object | Si respondió cada fuente: age es ok, not\_found, not\_published o unavailable; popularity es ok o unavailable. Una fuente que no responde no hace fallar la tool. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Me dice si una web es segura?**

No, y ninguna herramienta puede prometerlo. Te dice si hemos encontrado señales de estafa: que imite a una marca, que sea muy nueva o que aparezca en campañas de SMS fraudulentos. Si no hay señales, sigue siendo buena idea comprobar quién está detrás antes de pagar.

**¿Qué comprobáis exactamente?**

Cuatro cosas: el enlace, con las reglas de tu país (si imita a una marca, si usa un acortador o si oculta la web real); cuándo se registró el dominio, según su registro oficial; si está en el Majestic Million, la lista del millón de dominios más enlazados, y si aparece en campañas de SMS fraudulentos.

**¿Por qué una web conocida puede dar una señal de alarma?**

Porque los estafadores usan servicios conocidos: acortadores de enlaces, servicios para crear webs o tiendas y alojamientos gratuitos. Si sus mensajes llevan a uno de ellos, la señal se refiere a ese enlace concreto, no al servicio entero.

**¿Y si el registro no responde?**

Hacemos la comprobación con lo que sabemos y te lo indicamos en «Lo que hemos comprobado». Algunas extensiones, como .es, .de o .it, nunca publican la fecha de registro: no es una mala señal, y el resto de comprobaciones siguen contando.

**¿Qué hago si ya he comprado o he dado mis datos?**

Llama a tu banco cuanto antes para bloquear la tarjeta o intentar anular el pago, cambia las contraseñas que hayas escrito y guarda capturas de la web y de los mensajes. Después, denúncialo a la policía o al organismo de tu país que se ocupa de los fraudes en internet.

**¿Se guarda el enlace que compruebo?**

No. Se usa una vez para hacer la comprobación y no se guarda. Solo anotamos que se hizo una comprobación y el veredicto, sin el enlace. Si el enlace lleva datos tuyos (un código o tu email), puedes borrar lo que va detrás del dominio antes de pegarlo.

## Guías relacionadas

- [¿Cuándo se creó esta web?](cuando-se-creo-esta-web.md)
- [Popularidad de un dominio](popularidad-de-un-dominio.md)
- [Comprobar un enlace](comprobar-un-enlace.md)
