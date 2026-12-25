# Reservas para eventos · frontend

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

**Interfaz web para crear eventos, reservar cupos y administrar a las personas registradas. Habla con el backend por SOAP.**

[Backend SOAP](https://github.com/Jairo-Andres/Taller2_ArquisoftBack) · [Video de la demo](https://youtu.be/ykNY49uMCLs) · [Correrlo](#correrlo) · [English](#english)

![Pantalla para crear eventos, con la lista de eventos disponibles](docs/img/eventos.webp)

## Pantallas

| Ruta | Qué permite |
|---|---|
| `/` | Bienvenida y menú |
| `/create-event` | Crear, editar y eliminar eventos |
| `/make-reservation` | Reservar cupos en un evento |
| `/registrations` | Ver, editar y eliminar las reservas de cada evento |

## Cómo funciona

Cada acción arma un sobre XML, lo envía con Axios a `http://localhost:3001/wsdl` y lee la respuesta XML para actualizar la pantalla.

```mermaid
sequenceDiagram
    participant P as Pantalla
    participant S as Servicio SOAP
    participant D as PostgreSQL
    P->>S: makeReservation (XML)
    S->>D: Guarda la reserva y descuenta cupos
    S-->>P: Resultado (XML)
```

## Correrlo

Necesitas Node.js 18.17 o superior y el [backend](https://github.com/Jairo-Andres/Taller2_ArquisoftBack#correrlo) en marcha.

```bash
git clone https://github.com/Jairo-Andres/Taller2_ArquisoftFront.git
cd Taller2_ArquisoftFront
npm install
npm run dev
```

Abre <http://localhost:3000>. El backend solo acepta peticiones desde esa dirección.

## Autoría

Taller 2 de Arquitectura de Software, Pontificia Universidad Javeriana, 2024. Lo hicimos **Isabella Blanco** y **Jairo Andrés Sierra Combariza**. El documento de investigación (`.docx`) y la presentación (`.pdf`) están en este repositorio.

## Límites conocidos

- La dirección del backend está escrita en cada pantalla. Para usar otra hay que cambiarla en `src/pages/`.
- No tiene inicio de sesión ni pruebas automáticas.

## English

Web interface to create events, book seats and manage attendees. It sends SOAP requests to a separate [Node.js backend](https://github.com/Jairo-Andres/Taller2_ArquisoftBack).

- **Stack:** Next.js 14, React 18, TypeScript, Tailwind CSS and Axios.
- **Team:** Isabella Blanco and Jairo Andrés Sierra Combariza. University workshop, 2024.
