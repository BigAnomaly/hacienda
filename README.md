[Hacienda](https://apify.com/legaltech/hacienda?fpr=data)

# 💰 Búsqueda de anuncios de Hacienda en el BOE (TEU)

Este actor automatiza la búsqueda de notificaciones tributarias publicadas en el Tablón Edictal Único (TEU) del Boletín Oficial del Estado (BOE).

Está diseñado para detectar procedimientos fiscales, acuerdos, requerimientos e inspecciones cuando la notificación personal al obligado tributario no ha sido posible.

## 🧾 ¿Qué hace este actor?

El actor hacienda revisa diariamente los anuncios publicados en el TEU del BOE y localiza notificaciones relacionadas con:

- Procedimientos tributarios

Requerimientos de información

Acuerdos y propuestas de resolución

Actuaciones inspectoras

Subsanaciones y rectificación de errores

Permite comprobar automáticamente si existe alguna notificación publicada en el día actual para los términos indicados.

## 🔍 ¿Qué puedes buscar?

Puedes buscar por cualquier dato habitual en anuncios tributarios, como:

🆔 NIF / DNI

👤 Nombre del obligado tributario

📄 Número de expediente

🧾 Número de documento

🏙️ Municipio

📑 Tipo de procedimiento

## 📌 Tipos de anuncios detectados

Este actor está optimizado para detectar anuncios como:

Subsanación de discrepancias

Declaración – acuerdo

Propuesta de resolución

Requerimientos de la Inspección

Inicio de actuaciones inspectoras

Rectificación de errores

Ejemplo de estructura de anuncio (ficticio)

Municipio

Titular u obligado tributario

Tipo de procedimiento

Nº de documento

Nº de expediente

## 💡 ¿Por qué usar este actor?

Las notificaciones de Hacienda pueden implicar sanciones económicas, inspecciones fiscales o pérdida de plazos de alegaciones si no se actúa a tiempo.

Muchas comunicaciones se publican únicamente por edictos en el BOE.

Este actor te permite detectarlas el mismo día de su publicación.

### Casos de uso habituales

👤 Personas físicas y autónomos
Comprueba si tienes notificaciones tributarias pendientes.

🧑‍⚖️ Asesores fiscales y abogados
Monitoriza expedientes y actuaciones de clientes.

🏢 Empresas y gestorías
Control centralizado de notificaciones para múltiples NIFs.

🤖 Automatización de alertas
Integración con Zapier, Make o n8n para:

Emails automáticos

Alertas internas

Apertura de expedientes

## 🚀 ¿Cómo se utiliza?

Buscar anuncios de Hacienda en el BOE es muy sencillo:

Haz clic en Try for free

Introduce los términos de búsqueda en el campo searchTerms

(Opcional) Ajusta la timezone

Haz clic en Run

Consulta los resultados en la pestaña Dataset

## 📝 Parámetros de Entrada

Parámetro	Tipo / Ejemplo	Descripción
searchTerms (Requerido)	["00000000X", "EXP-2025-001", "subsanación", "inspección"]	NIF ficticio, nº de expediente, municipio o tipo de procedimiento
timezone (Opcional)	"Europe/Madrid"	Zona horaria usada para filtrar anuncios del día correcto. Por defecto: Europe/Madrid

### 📥 Ejemplo de entrada

{
"searchTerms": [
"00000000X",
"EXP-2025-001",
"subsanación discrepancias",
"inspección"
],
"timezone": "Europe/Madrid"
}

## 📊 Resultados

El actor devuelve un resultado por cada coincidencia encontrada.

Si un término no aparece en ningún anuncio, no se genera ningún resultado.

Los resultados contienen la información clave del procedimiento tributario.

Los datos se entregan en un Dataset, listo para:

Descarga en JSON / CSV

Integración con otros actores

Automatización de flujos fiscales