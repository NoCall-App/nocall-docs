<p align="center"><a href="https://nocall.io"><img src="https://github.com/NoCall-App.png?size=160" alt="NoCall logo" width="80" height="80"></a></p>

# Documentación de NoCall: quién me llama, comprobador de spam telefónico y API

[English](README.md) · **Español**

[NoCall](https://nocall.io) te dice quién te llama. Busca un número de teléfono para ver los reportes de la comunidad, su puntuación de riesgo y los comentarios, o comprueba un SMS, un enlace, un código QR o un email sospechoso. Los desarrolladores pueden hacer las mismas comprobaciones con una API REST.

Este repositorio es una copia de la [documentación oficial de NoCall](https://nocall.io/es/documentacion): una guía de cada herramienta y la referencia de la API.

**[Consultar un número](https://nocall.io)** · **[App Store](https://apps.apple.com/es/app/id6758396832)** · **[Google Play](https://play.google.com/store/apps/details?id=com.bytewall.nocall)** · **[Referencia de la API](docs/es/api/api.md)**

## Ejemplo rápido de la API

Crea una clave de API en tu cuenta de NoCall y consulta un número:

```bash
REQUEST_ID="$(uuidgen)" &&
curl --request POST 'https://api.nocall.io/v2/who-calls' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+12025550123","country":"US"}'
```

Cada llamada completada cuesta 1 crédito. Guarda la clave en tu servidor y no la subas nunca a un repositorio.

## Todas las guías

### Empezar

- [Inicio rápido](docs/es/empezar/inicio-rapido.md)
- [Inicio rápido de la API](docs/es/empezar/inicio-rapido-de-la-api.md)

### API

- [Referencia de la API](docs/es/api/api.md)

### Llamadas y números

- [¿Quién me llama?](docs/es/llamadas-y-numeros/quien-me-llama.md)
- [¿Se ha filtrado mi número?](docs/es/llamadas-y-numeros/se-ha-filtrado-mi-numero.md)
- [Inteligencia telefónica](docs/es/llamadas-y-numeros/inteligencia-telefonica.md)
- [Riesgo telefónico](docs/es/llamadas-y-numeros/riesgo-telefonico.md)
- [Consultar operador](docs/es/llamadas-y-numeros/consultar-operador.md)
- [Búsqueda inversa de empresa verificada](docs/es/llamadas-y-numeros/busqueda-inversa-de-empresa-verificada.md)
- [Formatos de teléfono](docs/es/llamadas-y-numeros/formatos-de-telefono.md)
- [¿Cuánto cuesta devolver esta llamada?](docs/es/llamadas-y-numeros/cuanto-cuesta-devolver-esta-llamada.md)
- [¿De dónde es este prefijo?](docs/es/llamadas-y-numeros/de-donde-es-este-prefijo.md)
- [Validador y formateador de números de teléfono](docs/es/llamadas-y-numeros/validador-y-formateador-de-numeros-de-telefono.md)
- [¿Es un móvil o un fijo?](docs/es/llamadas-y-numeros/es-un-movil-o-un-fijo.md)
- [¿Es un número de tarificación adicional?](docs/es/llamadas-y-numeros/es-un-numero-de-tarificacion-adicional.md)
- [Comprobador de wangiri: ¿esta llamada perdida es una estafa?](docs/es/llamadas-y-numeros/comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa.md)
- [¿Es legal esta llamada comercial?](docs/es/llamadas-y-numeros/es-legal-esta-llamada-comercial.md)
- [Investigar un número con IA](docs/es/llamadas-y-numeros/investigar-un-numero-con-ia.md)
- [¿Me piden marcar un código?](docs/es/llamadas-y-numeros/me-piden-marcar-un-codigo.md)
- [¿Es una estafa esta llamada?](docs/es/llamadas-y-numeros/es-una-estafa-esta-llamada.md)

### SMS y mensajes

- [Comprobar si un SMS es una estafa](docs/es/sms-y-mensajes/comprobar-si-un-sms-es-una-estafa.md)
- [¿Es real este SMS de una marca?](docs/es/sms-y-mensajes/es-real-este-sms-de-una-marca.md)
- [¿Quién me envía este SMS?](docs/es/sms-y-mensajes/quien-me-envia-este-sms.md)
- [¿Me piden el código que me llegó por SMS?](docs/es/sms-y-mensajes/me-piden-el-codigo-que-me-llego-por-sms.md)
- [¿Dónde denuncio un SMS fraudulento?](docs/es/sms-y-mensajes/donde-denuncio-un-sms-fraudulento.md)
- [Quita tus datos de un SMS](docs/es/sms-y-mensajes/quita-tus-datos-de-un-sms.md)
- [¿Llamo al número de este mensaje?](docs/es/sms-y-mensajes/llamo-al-numero-de-este-mensaje.md)
- [Campañas de SMS fraudulentos](docs/es/sms-y-mensajes/campanas-de-sms-fraudulentos.md)
- [Filtro antispam de SMS](docs/es/sms-y-mensajes/filtro-antispam-de-sms.md)
- [¿Qué es el smishing?](docs/es/sms-y-mensajes/que-es-el-smishing.md)

### Directorios

- [Prefijos](docs/es/directorios/prefijos.md)
- [Operadores](docs/es/directorios/operadores.md)
- [Códigos internacionales](docs/es/directorios/codigos-internacionales.md)
- [Números spam](docs/es/directorios/numeros-spam.md)
- [Tendencias](docs/es/directorios/tendencias.md)

### Enlaces, webs y email

- [Comprobar un enlace](docs/es/enlaces-webs-y-email/comprobar-un-enlace.md)
- [¿Es fiable esta web?](docs/es/enlaces-webs-y-email/es-fiable-esta-web.md)
- [¿Cuándo se creó esta web?](docs/es/enlaces-webs-y-email/cuando-se-creo-esta-web.md)
- [Popularidad de un dominio](docs/es/enlaces-webs-y-email/popularidad-de-un-dominio.md)
- [Comprobar el certificado SSL](docs/es/enlaces-webs-y-email/comprobar-el-certificado-ssl.md)
- [Consultar una dirección IP](docs/es/enlaces-webs-y-email/consultar-una-direccion-ip.md)
- [Herramientas de seguridad](docs/es/enlaces-webs-y-email/herramientas-de-seguridad.md)
- [¿Es seguro este código QR?](docs/es/enlaces-webs-y-email/es-seguro-este-codigo-qr.md)
- [¿Es real este email?](docs/es/enlaces-webs-y-email/es-real-este-email.md)

### Email y dominios

- [Registros MX de un dominio](docs/es/email-y-dominios/registros-mx-de-un-dominio.md)
- [Comprobar SPF](docs/es/email-y-dominios/comprobar-spf.md)
- [Comprobar DMARC](docs/es/email-y-dominios/comprobar-dmarc.md)
- [Comprobar DKIM](docs/es/email-y-dominios/comprobar-dkim.md)
- [¿Existe este email?](docs/es/email-y-dominios/existe-este-email.md)

## Ten en cuenta

Los resultados combinan reportes de la comunidad y análisis automatizado. Pueden ser incompletos o estar desactualizados, y no son una acusación verificada contra el titular de un número.

## Soporte

- Web: [nocall.io](https://nocall.io)
- Dudas: [preguntas frecuentes](https://nocall.io/es/preguntas-frecuentes)
- Email: [support@nocall.io](mailto:support@nocall.io)

La versión de [nocall.io](https://nocall.io/es/documentacion) es la oficial y puede ser más reciente que esta copia.

© Byteguard Sociedad Limitada. Todos los derechos reservados.
