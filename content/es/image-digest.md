---
title: Digest de imagen
status: Completed
category: Concepto
tags: ["aplicación", "seguridad", ""]
---

Un digest de imagen es un identificador único y basado en el contenido de una
[imagen de contenedor](/es/container-image/). Es un hash criptográfico (normalmente
SHA-256) del manifiesto de la imagen, tal como lo define la
[especificación de imágenes de OCI](https://specs.opencontainers.org/image-spec/#overview).
Si una etiqueta (tag) de imagen es como un apodo, es decir, un nombre legible y modificable que
puede asignarse a otra imagen en cualquier momento, un digest de imagen es como una
huella digital: es inmutable y siempre identifica el contenido exacto de una
imagen.

## Problema que aborda

Las imágenes de contenedor suelen identificarse por etiquetas (por ejemplo, `myapp:v1.0` o `myapp:latest`).
Las etiquetas son prácticas, pero modificables: quien administra el registro puede subir otra imagen
con la misma etiqueta en cualquier momento. Esto significa que dos despliegues que usan `myapp:latest`
pueden ejecutar un software totalmente distinto, lo que dificulta la reproducibilidad e introduce
riesgos de seguridad; por ejemplo, una etiqueta comprometida podría entregar sin aviso una imagen maliciosa.

## ¿Cómo ayuda?

Un digest de imagen ofrece una forma garantizada y a prueba de manipulaciones de hacer referencia a una
imagen de contenedor. Como el digest se calcula a partir del propio contenido de la imagen,
cualquier cambio en la imagen produce un digest distinto. Al hacer referencia a una imagen por su
digest (por ejemplo, `myapp@sha256:abc123...`), los equipos se aseguran de ejecutar siempre exactamente
la misma imagen, pase lo que pase con su etiqueta. Esto es especialmente importante
para las auditorías de seguridad, las compilaciones reproducibles y la integridad de la cadena de suministro
en los entornos de producción.

## Términos relacionados

- [Contenedor](/es/container/)
- [Imagen de contenedor](/es/container-image/)
