# AGENTS.md — 13-socket-server

Sistema de colas de tickets: REST Express + WebSocket.

## Stack

- Express 4.18.2
- TypeScript 5.2.2
- ws 8.18.2

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/presentation/tickets/` | Controller y rutas `/api/ticket` |
| `src/presentation/services/` | `TicketService` y `WssService` |
| `src/domain/interfaces/` | Ticket |
| `public/` | Frontend estático |

## Arquitectura

- HTTP y WSS comparten servidor; cada cambio en tickets se notifica por WebSocket.
- Datos en memoria.

## Convenciones

- Lógica en services; `WssService` es singleton.

## Precauciones

- Estado en memoria.
- Variables de entorno: `PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).
