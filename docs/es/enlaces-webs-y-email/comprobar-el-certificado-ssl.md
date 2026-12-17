# Comprobar el certificado SSL

> Página original: [nocall.io/es/documentacion/comprobar-el-certificado-ssl](https://nocall.io/es/documentacion/comprobar-el-certificado-ssl) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Sirve para cualquier web pública. Leemos el certificado que la web presenta en el puerto 443 (HTTPS) a quien pide ese dominio y lo comprobamos con las autoridades de certificación en las que confía Node.js (la lista de Mozilla, que los navegadores comparten en gran parte). Las webs que solo responden en otros puertos o que no usan HTTPS aparecen como no accesibles.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-certificado-ssl)**

## Para qué sirve

Comprueba el certificado SSL/TLS de una web: si los navegadores lo aceptan, si cubre el dominio, quién lo emitió, cuándo se emitió y cuándo caduca. Un certificado válido no significa que la web sea segura.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

El candado de la barra de direcciones solo indica que la conexión va cifrada. Pega un enlace o el nombre de una web para ver el certificado que hay detrás: si es de confianza y está en vigor, si se emitió para ese dominio, qué autoridad lo emitió y hace cuánto. Hacemos una sola conexión segura con la web para leerlo y no enviamos nada.

## Cómo usarlo

1. Copia el enlace o escribe el nombre de la web (por ejemplo, ejemplo.com). Solo se usa el dominio.
2. Pulsa «Comprobar el certificado». Nuestro servidor hace una conexión segura con la web en el puerto 443, lee el certificado que presenta y cierra la conexión.
3. Mira si el certificado es de confianza, si nombra al dominio y sus fechas. Que sea reciente es normal (se renuevan cada pocos meses), pero en una web que no conoces puede indicar que se acaba de montar.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://www.example.com/login
```

## Interpretar el resultado

No hemos podido leer un certificado: La web no ha completado una conexión segura en el puerto 443 (el motivo está abajo). Puede que no use HTTPS, que esté caída o que su nombre no lleve a ninguna parte. No escribas contraseñas ni datos de tarjeta en una web que no abre por HTTPS.

El certificado tiene problemas: Los navegadores mostrarían un aviso en esta web. No escribas contraseñas ni datos de tarjeta en ella y no ignores el aviso. Una tienda o un banco de verdad lo arreglan enseguida.

No hemos encontrado problemas en el certificado: El certificado es de confianza, está en vigor y se emitió para este dominio, así que la conexión va cifrada. Eso no significa que la web sea segura ni auténtica: las webs de estafa consiguen certificados válidos gratis en minutos. Comprueba quién está detrás antes de pagar.

No hay conexión segura en el puerto 443: puede que la web no use HTTPS, que esté caída o que su nombre no lleve a una dirección pública.

El certificado ha caducado. Los navegadores muestran un aviso a pantalla completa, y un negocio real lo renueva antes de que pase.

El certificado todavía no es válido: su fecha de inicio está en el futuro. Los navegadores muestran un aviso.

El certificado está autofirmado: ninguna autoridad de certificación lo respalda, así que los navegadores no lo aceptan.

El certificado no lleva a una autoridad que acepten los navegadores (una autoridad desconocida o privada, o falta un certificado intermedio).

El certificado se emitió para otros nombres, no para este dominio. Los navegadores muestran un aviso.

El certificado se emitió hace menos de 14 días. Es típico de una web recién montada, como muchas webs de estafa, pero también de la renovación periódica que reciben todos los certificados.

El certificado caduca en menos de 14 días. Normalmente se renueva solo, y por sí solo no es una mala señal.

## Limitaciones

> [!WARNING]
> El certificado es de confianza, está en vigor y se emitió para este dominio, así que la conexión va cifrada. Eso no significa que la web sea segura ni auténtica: las webs de estafa consiguen certificados válidos gratis en minutos. Comprueba quién está detrás antes de pagar.

Solo se usa el dominio: el servidor de NoCall busca su dirección, descarta las direcciones privadas y locales, y hace una conexión segura para leer el certificado, sin pedir ninguna página. No guardamos el dominio: solo anotamos que se hizo una comprobación y el resultado.

## Si algo falla

Eso no parece una web pública. Prueba con algo como ejemplo.com o pega el enlace completo.

El dominio no lleva a ninguna dirección (no existe o el DNS no ha respondido).

El dominio apunta a una dirección privada o local, así que no nos hemos conectado.

La web no ha respondido en 5 segundos.

La web ha rechazado la conexión en el puerto 443.

El puerto 443 ha respondido, pero no se ha podido establecer una conexión segura.

Has hecho muchas comprobaciones seguidas. Espera un rato y vuelve a intentarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

El certificado TLS que presenta una web en el puerto 443: si la cadena es de confianza, si incluye el dominio, quién lo emitió, cuándo se emitió y cuándo caduca, y la versión de TLS. Un solo handshake con una dirección pública que la propia API ha resuelto; no se envía nada. Una web inaccesible es un resultado con reachable false. Nunca da un veredicto de seguridad: las webs fraudulentas también tienen certificados válidos.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/ssl-check
POST https://api.nocall.io/v2/tools  {"tool":"ssl-check","url":"https://www.example.com/login","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| url | string (1–2000) | Sí | Un enlace, un nombre de host o una dirección de email, de 1 a 2000 caracteres. Solo se consulta su dominio y el enlace nunca se abre; website-legit además revisa el enlace tal como se pega con las reglas de enlaces del país, como link-check. Las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |
| country | string (enum, 55) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US. Se acepta igual que en las demás tools de webs, pero no cambia el resultado. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/ssl-check' \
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
    'https://api.nocall.io/v2/ssl-check',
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

const response = await fetch('https://api.nocall.io/v2/ssl-check', {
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
    "tool": "ssl-check",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "reachable": true,
      "unreachableReason": null,
      "ip": "93.184.215.14",
      "protocol": "TLSv1.3",
      "valid": true,
      "authorizationError": null,
      "hostnameMatch": true,
      "selfSigned": false,
      "subject": "example.com",
      "san": [
        "example.com",
        "*.example.com"
      ],
      "sanCount": 2,
      "issuerOrganization": "Example Trust Ltd",
      "issuerCommonName": "Example Trust TLS CA 1",
      "validFrom": "2026-09-15",
      "validTo": "2026-12-14",
      "ageDays": 43,
      "daysLeft": 47,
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
| reachable | boolean | Si se completó un handshake TLS en el puerto 443. false: consulta unreachableReason; todos los campos del certificado son entonces null. |
| unreachableReason | "dns\_failed" \| "private\_address" \| "timeout" \| "connection\_failed" \| "tls\_failed" \| null | dns\_failed, private\_address, timeout, connection\_failed o tls\_failed; null cuando la web es accesible. |
| ip | string \| null | La dirección a la que se conectó (la primera dirección pública a la que resolvió el dominio); null cuando falló el DNS o se rechazó una dirección. |
| protocol | string \| null | La versión de TLS negociada: TLSv1.3, TLSv1.2, TLSv1.1 o TLSv1. |
| valid | boolean \| null | Si la cadena es de confianza y está dentro de su periodo de validez. El nombre de host se comprueba aparte (hostnameMatch). |
| authorizationError | string \| null | El código de verificación de la cadena cuando valid es false, como CERT\_HAS\_EXPIRED o DEPTH\_ZERO\_SELF\_SIGNED\_CERT; null cuando es válido o la web es inaccesible. |
| hostnameMatch | boolean \| null | Si el certificado incluye el dominio (nombres alternativos del sujeto, comodines incluidos). |
| selfSigned | boolean \| null | Si el certificado está firmado con su propia clave. |
| subject | string \| null | El nombre común (CN) del sujeto. |
| san | array\<string> | Los nombres alternativos DNS del sujeto, en minúsculas: los 50 primeros. |
| sanCount | integer | El número total de nombres alternativos DNS del sujeto, incluidos los que van más allá de los 50 primeros. |
| issuerOrganization | string \| null | La organización del emisor: la autoridad de certificación. |
| issuerCommonName | string \| null | El nombre común del emisor: el certificado de la CA que lo firmó. |
| validFrom | string \| null | Primer día (UTC) en que el certificado es válido. |
| validTo | string \| null | Último día (UTC) en que el certificado es válido. |
| ageDays | integer \| null | Días completos desde validFrom; null cuando la web es inaccesible o el certificado aún no es válido. |
| daysLeft | integer \| null | Días completos hasta validTo; negativo una vez caducado. |
| signals | array\<"unreachable" \| "expired" \| "not\_yet\_valid" \| "self\_signed" \| "untrusted\_chain" \| "hostname\_mismatch" \| "issued\_recently" \| "expires\_soon"> | unreachable, expired, not\_yet\_valid, self\_signed, untrusted\_chain, hostname\_mismatch, issued\_recently o expires\_soon. |
| attention | boolean | Si hay alguna señal distinta de issued\_recently y expires\_soon. Nunca da un veredicto de seguridad: un certificado válido no hace que una web sea legítima. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Un certificado válido significa que la web es segura?**

No. Solo significa que la conexión entre tú y la web va cifrada y que el certificado se emitió para ese dominio. Cualquiera puede conseguir uno gratis en minutos, también los estafadores, así que la mayoría de las webs de estafa tienen un certificado válido y un candado.

**Entonces, ¿para qué sirve comprobarlo?**

Porque un certificado malo es un aviso claro: si está caducado, autofirmado o emitido para otro nombre, los navegadores te avisan, y una tienda o un banco de verdad lo arreglan enseguida. Y un certificado emitido hace pocos días en una web que dice llevar años funcionando merece una segunda mirada.

**¿Por qué el certificado es tan reciente?**

La mayoría de los certificados duran 90 días o menos y se renuevan solos, así que una fecha reciente es normal. Solo importa junto con otras señales, como un dominio registrado hace pocos días.

**¿Qué significa que no lo aceptan los navegadores?**

Que el certificado no lleva a una autoridad de certificación que los navegadores reconozcan: puede estar autofirmado, emitido por una autoridad privada o puede que a la web le falte parte de su cadena. El código entre paréntesis es el motivo técnico.

**¿Abrís la web?**

No. Solo hacemos la conexión segura y leemos el certificado que presenta la web. No se pide ninguna página, no se envía nada y la conexión se cierra enseguida.

**¿Guardáis la web que compruebo?**

No. El dominio se usa una vez para la comprobación y no se guarda. Solo anotamos que se hizo una comprobación y el resultado, por ejemplo caducado o sin problemas.

## Guías relacionadas

- [¿Es fiable esta web?](es-fiable-esta-web.md)
- [Consultar una dirección IP](consultar-una-direccion-ip.md)
- [Comprobar un enlace](comprobar-un-enlace.md)
