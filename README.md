# Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

Chat en tiempo real con Socket.IO
Para los GenZ: Whatsapp con socket.io

Objetivo
En esta actividad desarrollarás un chat en tiempo real utilizando:

Node.js + Express para el backend
Socket.IO para la comunicación en tiempo real
Astro para el frontend
El objetivo es entender cómo funciona la comunicación bidireccional entre cliente y servidor mediante eventos.

Requisitos
Tu aplicación debe permitir:

Introducir un nombre de usuario al entrar al chat.
Enviar mensajes en tiempo real.
Mostrar los mensajes enviados por todos los usuarios conectados.
Mostrar cuando un usuario entra o sale del chat.
Todos los usuarios conectados deben ver los mensajes instantáneamente, sin recargar la página.

Requisitos técnicos
Backend
Debes crear un servidor con:

Node.js
Express
Socket.IO
El servidor debe:

aceptar conexiones de clientes
recibir mensajes
retransmitirlos a todos los usuarios conectados
Frontend
Debes usar Astro para construir la interfaz.

La página debe contener:

campo para nombre de usuario
lista de mensajes
campo para escribir mensajes
botón para enviar
La comunicación con el servidor debe realizarse mediante Socket.IO client.

Mejoras
Añade algo como:

timestamps en los mensajes
lista de usuarios conectados
indicador de "usuario está escribiendo..."
estilos personalizados
****\*\*****\*\*\*\*****\*\*****\_\_****\*\*****\*\*\*\*****\*\***** <-- ¿se te ocurre alguna mejora mejor? ponla aquí! :D
Entrega
La entrega debe incluir un zip con:

un README.md con:
las url de los repositorios (cliente + servidor) de los proyectos.
instrucciones para ejecutar el servidor.
instrucciones para ejecutar el cliente.
problemas encontrados y soluciones.
el código fuente del cliente.
el código fuente del servidor

---

Pizarra colaborativa en tiempo real
Objetivo
En esta actividad crearás una pizarra colaborativa donde varios usuarios puedan dibujar simultáneamente en tiempo real.

Cuando un usuario dibuje en el lienzo, todos los demás usuarios conectados deberán ver el dibujo inmediatamente.

La aplicación utilizará:

Node.js + Express
Socket.IO
Astro
HTML Canvas
Requisitos
La aplicación debe permitir:

Dibujar sobre un canvas con el ratón.
Enviar los trazos al servidor.
Mostrar los trazos en todos los navegadores conectados en tiempo real.
Permitir limpiar el canvas.
Requisitos técnicos
Backend
El servidor debe:

aceptar conexiones mediante Socket.IO
recibir eventos de dibujo
retransmitirlos al resto de usuarios
Ejemplo de eventos:

draw:start
draw:move
draw:end
clear
Frontend
La interfaz debe incluir:

un canvas
un botón Limpiar
Cuando el usuario dibuje:

se envía la información del trazo al servidor
el servidor la envía al resto de clientes
todos los clientes dibujan el trazo
Información que puede enviarse
Cada evento puede incluir datos como:

{
x: number,
y: number,
color: string,
size: number
}
Mejoras
Implementa 1 o 2 mejoras extra:

selección de color
grosor de línea
nombre de usuario
guardar el estado del canvas
****\*\*****\*\*\*\*****\*\*****\_\_****\*\*****\*\*\*\*****\*\***** <-- ¿se te ocurre alguna mejora mejor? ponla aquí! :D
Entrega
La entrega debe incluir un zip con:

un README.md con:
las url de los repositorios (cliente + servidor) de los proyectos.
instrucciones para ejecutar el servidor.
instrucciones para ejecutar el cliente.
problemas encontrados y soluciones.
el código fuente del cliente.
el código fuente del servidor.
