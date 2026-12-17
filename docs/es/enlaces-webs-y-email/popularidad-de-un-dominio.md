# Popularidad de un dominio

> Página original: [nocall.io/es/documentacion/popularidad-de-un-dominio](https://nocall.io/es/documentacion/popularidad-de-un-dominio) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con dominios de cualquier país. Majestic elabora el Majestic Million rastreando los enlaces de toda la web y lo publica con licencia CC BY 3.0; nuestra copia se actualiza cada semana. Buscamos el dominio que escribes y los dominios de los que forma parte (para tienda.ejemplo.com, también ejemplo.com).

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-fiable-esta-web)**

## Para qué sirve

Comprueba si una web está entre el millón de dominios que más enlaces reciben, según la lista Majestic Million, y en qué puesto. Una web conocida no siempre es segura, y una tienda pequeña y legítima no suele aparecer.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Las webs muy conocidas reciben enlaces de miles de otras webs. Escribe un dominio o pega un enlace y te decimos si está en el Majestic Million, la lista del millón de dominios que más enlaces reciben, y en qué puesto. Es una pista, no una prueba: mide enlaces, no seguridad.

## Cómo usarlo

1. Escribe un dominio como ejemplo.com, o pega un enlace o una dirección de email: solo usamos el dominio.
2. Pulsa «Consultar la popularidad». Buscamos el dominio, y los dominios de los que forma parte, en nuestra copia del Majestic Million.
3. Lee el resultado: su puesto, desde cuántas redes y direcciones distintas la enlazan y qué significa.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://shop.example.com/cart
```

## Interpretar el resultado

Es un dominio muy enlazado: Está entre el millón de dominios que más enlaces reciben de otras webs. Eso indica que es conocido, no que sea seguro: los acortadores de enlaces y los servicios para crear webs también están en la lista, y los estafadores los usan.

No está en el Majestic Million: Ni este dominio ni el dominio del que forma parte están en la lista. Es lo normal en la mayoría de las webs legítimas, como una tienda pequeña o un negocio local. Solo es una mala señal si la web dice ser una gran marca o un banco.

Puesto: la posición del dominio en la lista. El 1 es el dominio con más enlaces de internet, y el 1.000.000, el último que entra.

Redes distintas: cuántas redes /24 diferentes alojan webs que enlazan a este dominio. Majestic ordena la lista por este número porque es difícil de inflar.

Direcciones IP distintas: cuántas direcciones IP diferentes alojan webs que enlazan a este dominio.

Dominio del que forma parte: si escribes una dirección como tienda.ejemplo.com y en la lista solo está ejemplo.com, te mostramos el puesto de ejemplo.com.

## Limitaciones

> [!WARNING]
> Ni este dominio ni el dominio del que forma parte están en la lista. Es lo normal en la mayoría de las webs legítimas, como una tienda pequeña o un negocio local. Solo es una mala señal si la web dice ser una gran marca o un banco.

Buscamos el dominio en nuestra copia de la lista: no se consulta a nadie más y nunca abrimos la web. Solo sale de tu navegador el dominio, y no lo guardamos.

## Si algo falla

Eso no parece una web pública. Prueba con algo como ejemplo.com o pega el enlace completo.

La lista de popularidad no está disponible ahora mismo. Vuelve a intentarlo más tarde.

Has hecho muchas comprobaciones seguidas. Espera un rato y vuelve a intentarlo.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

El puesto del dominio, o del dominio superior listado más cercano, en el Majestic Million (el millón de dominios más enlazados, CC BY 3.0), con sus subredes e IP de referencia. La mayoría de las webs legítimas no aparecen; un puesto es una pista, no una prueba. Muestra la atribución de source junto al puesto.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/domain-popularity
POST https://api.nocall.io/v2/tools  {"tool":"domain-popularity","url":"https://shop.example.com/cart","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| url | string (1–2000) | Sí | Un enlace, un nombre de host o una dirección de email, de 1 a 2000 caracteres. Solo se consulta su dominio y el enlace nunca se abre; website-legit además revisa el enlace tal como se pega con las reglas de enlaces del país, como link-check. Las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |
| country | string (enum, 55) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US. Se acepta igual que en las demás tools de webs, pero no cambia el resultado. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/domain-popularity' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"url":"https://shop.example.com/cart","country":"ES"}'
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
    'https://api.nocall.io/v2/domain-popularity',
    method='POST',
    data=json.dumps({'url': 'https://shop.example.com/cart', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/domain-popularity', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ url: 'https://shop.example.com/cart', country: 'ES' }),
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
    "tool": "domain-popularity",
    "result": {
      "domain": "shop.example.com",
      "domainAscii": "shop.example.com",
      "ranked": true,
      "rank": 1043,
      "rankedDomain": "example.com",
      "refSubnets": 48211,
      "refIps": 81233,
      "listSize": 1000000,
      "updated": "2026-10-26",
      "source": {
        "name": "Majestic Million",
        "url": "https://majestic.com/reports/majestic-million",
        "license": "CC BY 3.0",
        "licenseUrl": "https://creativecommons.org/licenses/by/3.0/"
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
| ranked | boolean | Si el dominio o un dominio superior está en el Majestic Million. La mayoría de las webs legítimas no lo están. |
| rank | integer \| null | Puesto global en la lista (1 es el más enlazado); null si no está. |
| rankedDomain | string \| null | El nombre listado: el propio dominio o el dominio superior cuyo puesto es este. |
| refSubnets | integer \| null | Subredes /24 distintas que enlazan al nombre listado. |
| refIps | integer \| null | Direcciones IP distintas que enlazan al nombre listado. |
| listSize | integer | Dominios de la copia cargada de la lista. |
| updated | string | El día en que la API cargó esta copia de la lista (se actualiza cada semana). |
| source | object | La atribución que pide la licencia CC BY 3.0 de la lista (name, url, license, licenseUrl): muéstrala junto al puesto. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es el Majestic Million?**

Una lista gratuita del millón de dominios que reciben enlaces desde más redes distintas de internet. La publica Majestic, una empresa que rastrea los enlaces de la web, con licencia CC BY 3.0.

**Si una web está en la lista, ¿es segura?**

No. La lista mide cuántas webs la enlazan, no si es de fiar. Están los grandes servicios, pero también acortadores de enlaces y servicios para crear webs que los estafadores usan a menudo.

**Si no está en la lista, ¿es una estafa?**

No. La gran mayoría de las webs legítimas no están: una tienda pequeña, un restaurante o la web de un profesional rara vez entran en el primer millón. Solo llama la atención si la web dice ser una gran marca, un banco o un organismo público.

**¿Cada cuánto se actualiza?**

Cargamos una copia nueva de la lista cada semana. El resultado indica el día de la copia que hemos usado.

## Guías relacionadas

- [¿Es fiable esta web?](es-fiable-esta-web.md)
- [¿Cuándo se creó esta web?](cuando-se-creo-esta-web.md)
- [Comprobar un enlace](comprobar-un-enlace.md)
