# Comprobar DMARC

> Página original: [nocall.io/es/documentacion/comprobar-dmarc](https://nocall.io/es/documentacion/comprobar-dmarc) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con dominios de cualquier país. Buscamos el registro como lo hacen los servidores de correo: en el propio dominio y, si no lo tiene, en sus dominios superiores (hasta cinco niveles). Las direcciones de los informes solo se muestran con su dominio.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-dmarc)**

## Para qué sirve

Revisa el DMARC de un dominio: su política (none, quarantine o reject), si la hereda, a qué correo se aplica, la alineación y adónde van los informes.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

DMARC dice a los servidores de correo qué hacer con un email que dice venir de un dominio pero no pasa sus comprobaciones: entregarlo, mandarlo a spam o rechazarlo. Escribe un dominio, una dirección de email o un enlace y te enseñamos su política DMARC y qué significa.

## Cómo usarlo

1. Escribe el dominio que quieres revisar, o pega una dirección de email o un enlace: solo usamos su dominio.
2. Pulsa «Comprobar DMARC». Buscamos su registro en \_dmarc y, si no lo tiene, en sus dominios superiores, igual que hacen los servidores de correo.
3. Fíjate en la política: «reject» o «quarantine» sobre el 100 % del correo protege el dominio; «none» solo vigila.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
v=DMARC1; p=reject; rua=mailto:[email protected]
```

## Interpretar el resultado

Este dominio no tiene DMARC: No pide a los servidores que frenen el correo que se hace pasar por él, así que es más fácil suplantarlo.

El registro DMARC tiene errores: Los servidores pueden ignorarlo, y el dominio queda como si no tuviera DMARC. Las señales de abajo dicen qué falla.

DMARC solo vigila: La política es «none»: el dominio recibe informes, pero el correo falso en su nombre se sigue entregando.

DMARC solo protege una parte del correo: La política se aplica a una parte del correo que falla; el resto se entrega como si no hubiera política.

El correo falso va a spam: La política es «quarantine»: los servidores mandan a la carpeta de spam el correo que no pasa las comprobaciones.

El correo falso se rechaza: La política es «reject»: los servidores rechazan el correo que se hace pasar por este dominio. Es la protección más fuerte.

none: solo vigilar

quarantine: mandar a spam

reject: rechazar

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

La política DMARC de un dominio (RFC 7489, con la búsqueda de DMARCbis en los dominios superiores): el registro, dónde se encontró, la política efectiva (none, quarantine o reject), el porcentaje, la alineación de DKIM y SPF y los dominios que reciben los informes, nunca una dirección completa. No se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/dmarc-check
POST https://api.nocall.io/v2/tools  {"tool":"dmarc-check","domain":"example.com"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| domain | string (1–320) | Sí | Un dominio, o una dirección de email o un enlace del que se usa el dominio, hasta 320 caracteres. Solo nombres públicos: las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/dmarc-check' \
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
    'https://api.nocall.io/v2/dmarc-check',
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

const response = await fetch('https://api.nocall.io/v2/dmarc-check', {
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
    "tool": "dmarc-check",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "found": true,
      "record": "v=DMARC1; p=none; rua=mailto:[email protected]",
      "foundAt": "example.com",
      "inherited": false,
      "policy": "none",
      "subdomainPolicy": null,
      "effectivePolicy": "none",
      "percentage": 100,
      "alignment": {
        "dkim": "relaxed",
        "spf": "relaxed"
      },
      "reports": {
        "aggregate": [
          "example.com"
        ],
        "failure": []
      },
      "signals": [
        "policy_none"
      ],
      "valid": true,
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
| domain | string | El dominio en Unicode. |
| domainAscii | string | El mismo dominio en ASCII (punycode), tal como lo ve el DNS. |
| found | boolean | Si al dominio se le aplica un registro DMARC (propio o de un dominio superior). |
| record | string \| null | El registro DMARC; null si no hay ninguno o hay más de uno. |
| foundAt | string \| null | El dominio cuyo registro \_dmarc se aplica (este o uno superior), en Unicode. |
| inherited | boolean | Si el registro es de un dominio superior (búsqueda de DMARCbis). |
| policy | "none" \| "quarantine" \| "reject" \| null | La etiqueta p=: none, quarantine o reject. |
| subdomainPolicy | "none" \| "quarantine" \| "reject" \| null | La etiqueta sp=, o null. |
| effectivePolicy | "none" \| "quarantine" \| "reject" \| null | Lo que se aplica a este dominio: p, o sp si el registro es heredado. |
| percentage | integer (0–100) | pct: la parte del correo que falla a la que se aplica la política, 100 si no se indica. |
| alignment | object | La alineación de DKIM y SPF (adkim y aspf): relaxed o strict. |
| reports | object | Los dominios que reciben los informes agregados (rua) y de fallos (ruf); nunca una dirección completa. |
| signals | array\<"no\_dmarc" \| "multiple\_records" \| "syntax\_error" \| "policy\_none" \| "partial\_percentage" \| "no\_aggregate\_reports" \| "inherited" \| "weaker\_subdomain\_policy"> | no\_dmarc, multiple\_records, syntax\_error, policy\_none, partial\_percentage, no\_aggregate\_reports, inherited o weaker\_subdomain\_policy. |
| valid | boolean | Si el registro se puede leer y tiene política. |
| attention | boolean | Si el resultado merece una revisión: sin DMARC, un registro no válido, la política none o un porcentaje por debajo de 100. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es DMARC?**

Domain-based Message Authentication, Reporting and Conformance: un registro DNS que dice a los servidores qué hacer con el correo que usa un dominio en «De» pero no pasa SPF ni DKIM. También pide informes, para que el dueño vea quién envía correo en nombre de su dominio.

**¿Qué significan none, quarantine y reject?**

«none» solo vigila: el correo se entrega como siempre y el dueño recibe informes. «quarantine» manda a spam el correo que falla. «reject» lo rechaza. Lo habitual es empezar con «none», leer los informes e ir subiendo hasta «reject».

**Si un dominio tiene DMARC, ¿todo su correo es legítimo?**

No. DMARC hace difícil usar ese dominio exacto en «De», pero un estafador puede registrar un dominio parecido con su propio DMARC. Revisa el dominio del remitente letra a letra, o pega las cabeceras en «¿Es real este email?».

**¿Por qué dice que el registro es heredado?**

Un subdominio sin registro propio (correo.ejemplo.com) usa el de su dominio superior (ejemplo.com), con la política de subdominios (sp) si la tiene.

## Guías relacionadas

- [Comprobar SPF](comprobar-spf.md)
- [Comprobar DKIM](comprobar-dkim.md)
- [¿Es real este email?](../enlaces-webs-y-email/es-real-este-email.md)
