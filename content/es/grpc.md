---
title: gRPC
status: Completed
category: Tecnología
tags: ["redes", "", ""]
---

[gRPC](https://grpc.io/) es una forma de que distintos programas se comuniquen entre sí a través de una red.
Se puede pensar en él como un sistema telefónico en el que un programa llama a otro para pedirle información o pedirle que haga algo.
A diferencia de métodos más antiguos que envían los mensajes como texto (lo que es lento y usa más datos),
gRPC envía los mensajes en un formato compacto que las computadoras pueden leer más rápido.

## Problema que aborda

Cuando los programas necesitan compartir información con frecuencia, enviar mensajes de texto de un lado a otro puede ser lento.
Imagina tener que enviar una carta detallada cada vez que quieres hacer una pregunta sencilla: lleva tiempo escribirla, enviarla y leerla.
El problema crece cuando hay muchos programas trabajando juntos
y cada uno necesita respuestas rápidas de los demás.

Además, cuando los programas están escritos en distintos lenguajes de programación,
necesitan una forma común de entenderse.
Sin reglas claras sobre cómo deben comunicarse, pueden aparecer errores y malentendidos.

## ¿Cómo ayuda?

gRPC resuelve esto usando un formato compacto para enviar la información,
que es más rápido de transmitir y de procesar.
También permite definir una sola vez cómo deben comunicarse los programas
y luego genera automáticamente el código necesario para los distintos lenguajes de programación que admite el protocolo.

gRPC permite que los programas envíen y reciban información al mismo tiempo,
como si mantuvieran una conversación en lugar de intercambiar cartas.
Por ejemplo, en una aplicación de transporte compartido,
el teléfono de un conductor puede enviar continuamente su ubicación
mientras recibe nuevas solicitudes de pasajeros y cambios de ruta.
