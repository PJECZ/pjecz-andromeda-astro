---
layout: ../layouts/MarkdownLayout.astro
title: Datos Abiertos
---

# API de Datos Abiertos

El Poder Judicial del Estado de Coahuila de Zaragoza pone a disposición del público una API (interfaz de programación de aplicaciones) para consultar de forma automatizada la misma información que publica en su sitio web. Está pensada para personas desarrolladoras, despachos, instituciones académicas y empresas que deseen integrar esta información en sus propias aplicaciones.

## Información disponible

Módulos en formato JSON:

- Audiencias
- Autoridades
- Distritos
- Edictos
- Glosas
- Listas de Acuerdos
- Materias
- Peritos
- REDAMS (Registro Estatal de Deudores Alimentarios Morosos)
- REPSVM – Agresores (Registro Estatal de Personas Sancionadas por Violencia contra las Mujeres)
- Tipos de Peritos
- Versiones Públicas de Sentencias

Módulos con descarga de archivos PDF:

- Edictos
- Glosas
- Listas de Acuerdos
- Versiones Públicas de Sentencias

La documentación técnica (Swagger) está en [https://datos.justiciadigital.gob.mx/docs](https://datos.justiciadigital.gob.mx/docs)

## Cómo obtener una clave de acceso

Para usar la API se necesita una clave de acceso (API-Key). Para solicitarla, escriba un [mensaje por correo electrónico](#contacto) con los siguientes datos:

- Nombre completo.
- Correo electrónico.
- Empresa, institución o despacho, si aplica.
- Uso que dará a la información.
- Declaración de que respetará las [Políticas de Uso](https://justiciadigital.gob.mx/service_terms)

La clave es personal e intransferible. Debe enviarse en el encabezado X-Api-Key de cada solicitud. Le pedimos no publicarla en repositorios ni incluirla en código del lado del cliente.

## Vigencia y renovación

La clave tiene una vigencia de un año. Para renovarla, escriba un [mensaje por correo electrónico](#contacto) solicitando una nueva clave, con algunos días de anticipación para evitar interrupciones en su servicio.

## Límites de consultas y descargas

| Límite | Cantidad | Cómo se cuenta |
| --- | --- | --- |
| Consultas | 1,000 por día | De medianoche a medianoche, hora del centro de México. Cuentan todas las peticiones hechas con la clave, incluidas las descargas de PDF y las que sean rechazadas. |
| Descargas de PDF | 20 por hora | Se cuentan las descargas de los últimos 60 minutos. |

Al alcanzar cualquiera de los dos límites, la API responde con el código HTTP 429. En el caso de las descargas de PDF, el encabezado Retry-After indica cuántos segundos faltan para poder descargar de nuevo. La cuota diaria se restablece a la medianoche.

Los límites están sujetos a cambio sin previo aviso. Recomendamos almacenar en caché los resultados que se consultan con frecuencia y descargar cada archivo una sola vez.

Todas las solicitudes quedan registradas.

## Condiciones de uso

Al utilizar la API, usted acepta las [Políticas de Uso](https://justiciadigital.gob.mx/service_terms). Entre ellas:

- Puede copiar, distribuir, adaptar y aprovechar la información, incluso con fines comerciales, siempre que otorgue el crédito al Poder Judicial del Estado de Coahuila de Zaragoza como autor y, cuando sea posible, indique la fuente.
- No debe usar la información para engañar, alterar su sentido ni dar a entender que el Poder Judicial respalda su producto o servicio.
- El Poder Judicial no se hace responsable de la interpretación que se haga de la información, no garantiza la disponibilidad continua del servicio y puede modificarlo o suspenderlo en cualquier momento.
- El uso no autorizado puede ser sancionado conforme a la ley. Cualquier controversia se somete a los tribunales competentes de Saltillo, Coahuila.

## Revocación por mal uso

Si se detecta un mal uso de una clave, como la extracción masiva de información o compartirla con terceros, la clave será revocada de inmediato y sin previo aviso.

## <a name="contacto"></a>Contacto

Para solicitudes de clave y dudas técnicas: informatica en pjecz.gob.mx
