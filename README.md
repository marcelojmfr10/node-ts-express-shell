# 13-socket-server

Sistema de colas de tickets: REST Express + WebSocket.

## Stack

- Express 4.18.2
- TypeScript 5.2.2
- ws 8.18.2

## Arquitectura

- HTTP y WSS comparten servidor; cada cambio en tickets se notifica por WebSocket.
- Datos en memoria.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/presentation/tickets/` | Controller y rutas `/api/ticket` |
| `src/presentation/services/` | `TicketService` y `WssService` |
| `src/domain/interfaces/` | Ticket |
| `public/` | Frontend estático |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `tsnd --respawn --clear src/app.ts` |
| `npm run build` | `rimraf ./dist && tsc` |
| `npm start` | `npm run build && node dist/app.js` |

## Notas

- Estado en memoria.
