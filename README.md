# Javascript-Nodejs-API-Gateway-Intelligence-Agent-Controller-Class

# Application Server — AI Agent Gateway API Documentation

A server-side **Backend-for-Frontend (BFF) / API Gateway** built on Node.js and Express. It acts as a secure proxy layer between client/browser applications and the internal **Intelligence Agent Microservice**, hiding internal infrastructure details (`HOST_IAGENT`, `PORT_IAGENT`), normalizing responses, and managing a **10-second grace period** (`GRACE_PERIOD_MS`) for session closures (supporting browser refreshes and accidental tab closes via `closure-cancel`).

---

## Table of Contents

- [Architecture & Key Features](#architecture--key-features)
  - [Proxy Architecture & Sequence Diagrams](#proxy-architecture--sequence-diagrams)
  - [Grace Period & Closure Cancellation Mechanism](#grace-period--closure-cancellation-mechanism)
- [Environment Configuration](#environment-configuration)
- [Gateway API Endpoints Reference](#gateway-api-endpoints-reference)
  - [1. Initialize Agent Session (`POST /init-agent`)](#1-initialize-agent-session)
  - [2. Send Message (`POST /send-message`)](#2-send-message)
  - [3. Create Custom Model (`POST /create-custom-model`)](#3-create-custom-model)
  - [4. Fix / Update Model System (`POST /fix-model-system`)](#4-fix--update-model-system)
  - [5. Consult Expired Session (`POST /expired-session-consult`)](#5-consult-expired-session)
  - [6. Notify Session Closure with Grace Period (`POST /closure-notify`)](#6-notify-session-closure-with-grace-period)
  - [7. Cancel Pending Session Closure (`POST /closure-cancel`)](#7-cancel-pending-session-closure)
  - [8. Export Conversation History (`POST /export-history`)](#8-export-conversation-history)
- [Error Handling & Upstream Propagation](#error-handling--upstream-propagation)

---

## Architecture & Key Features

### Proxy Architecture & Sequence Diagrams

1. **Network Isolation:** Client applications communicate exclusively with the Application Server (`ApiIAgentController`), which forwards requests internally to `http://${HOST_IAGENT}:${PORT_IAGENT}/api`.
2. **Response Sanitization:** Stripping internal fields (such as raw `history` arrays on `/send-message`), the gateway returns lightweight, client-ready payloads containing only the required fields (`answer`, `sessionId`, `status`, etc.).
3. **Resilient Grace-Period Closure:** Designed specifically for web frontends using `navigator.sendBeacon()` or `unload`/`pagehide` events. When a user reloads a page, `/closure-notify` schedules deletion after `10,000 ms`, allowing the reloaded page to rescue the session via `/closure-cancel`.

#### 1. Standard Request Forwarding Flow

```mermaid
sequenceDiagram
    autonumber
    actor Browser as Client App / Browser
    participant Gateway as App Server (ApiIAgentController)
    participant Agent as Private Intelligence Agent (:4500/api)

    Browser->>Gateway: POST /init-agent { mode?, appName? }
    Note over Gateway: Defaults: mode="NormalDB", appName="NotDefinedApp"
    Gateway->>Agent: POST /api/init-agent
    Agent-->>Gateway: 200 OK { success, sessionId, message }
    Gateway-->>Browser: 200 OK { success, message, sessionId, status: 200 }

    Browser->>Gateway: POST /send-message { sessionId, message, type, ... }
    Gateway->>Agent: POST /api/send-message
    Agent-->>Gateway: 200 OK { success, answer, history }
    Note over Gateway: Strips full history to minimize payload size
    Gateway-->>Browser: 200 OK { success, message, answer, status: 200 }
```

#### 2. Grace Period Closure & Page Reload Recovery Flow

```mermaid
sequenceDiagram
    autonumber
    actor Browser as Client App / Browser
    participant Gateway as App Server (ApiIAgentController)
    participant Map as pendingClosures (Map)
    participant Agent as Private Intelligence Agent (:4500/api)

    Browser->>Gateway: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Gateway->>Map: Schedule setTimeout(10,000 ms) for "sess-1"
    Gateway-->>Browser: 204 No Content (Immediate response)

    alt User Reloaded Page Within 10 Seconds
        Browser->>Gateway: POST /closure-cancel { activeSessionIds: ["sess-1"] }
        Gateway->>Map: clearTimeout("sess-1") & delete from Map
        Gateway-->>Browser: 200 OK { cancelledIds: ["sess-1"] }
        Note over Agent: Session remains active and untouched!
    else 10 Seconds Elapse Without Cancellation
        Map->>Gateway: Grace period timer fires
        Gateway->>Agent: POST /api/closure-notify { activeSessionIds: ["sess-1"] }
        Agent-->>Gateway: 204 No Content
        Gateway->>Map: Delete "sess-1" from pendingClosures
    end
```

### Grace Period & Closure Cancellation Mechanism
- **Grace Period Duration:** Hardcoded to `10000` ms (`10` seconds) via `GRACE_PERIOD_MS`.
- **Timer Resetting:** Calling `/closure-notify` multiple times for the same `sessionId` resets its `10`-second countdown rather than creating duplicate timers.
- **Immediate Acknowledgement:** `/closure-notify` immediately returns `204 No Content` to the browser so page navigation or tab closure is never blocked.

---

## Environment Configuration

| Variable | Default | Description |
| :--- | :--- | :--- |
| `HOST_IAGENT` | `127.0.0.1` | Private host IP/domain of the internal Intelligence Agent service. |
| `PORT_IAGENT` | `4500` | Private port where the internal Intelligence Agent service listens. |

---

## Gateway API Endpoints Reference

All endpoints accept `application/json` and use the HTTP `POST` method. *(Mount prefix depends on your Express app configuration, e.g., `/api/agent` or `/ajax`).*

---

### 1. Initialize Agent Session

Initializes a new AI agent session by forwarding the request to the private Intelligence Agent service. Provides safe fallback defaults if `mode` or `appName` are omitted.

- **URL:** `/init-agent`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `mode` | `string` | No | `"NormalDB"` | Context window operating mode forwarded to the agent service. |
| `appName` | `string` | No | `"NotDefinedApp"` | Client application identifier. |

#### Example Request

```bash
curl -X POST http://localhost:3000/init-agent \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "Normal",
    "appName": "web-portal"
  }'
```

#### Success Response (`200 OK`)

```json
{
  "success": true,
  "message": "Intelligence Agent sucessfully initialized",
  "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
  "status": 200
}
```

---

### 2. Send Message

Forwards a user message or generation prompt to an active session and returns the AI's `answer` (omitting the full server-side `history` array to keep network payloads compact).

- **URL:** `/send-message`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | — | Active session identifier obtained from `/init-agent`. |
| `message` | `string` | **Yes** | — | Non-empty user prompt or chat message. |
| `type` | `string` | **Yes** | — | Execution type: `"chat"` or `"generate"`. |
| `promptWrapper` | `string` | **Conditional** | — | **Required when `type` is `"generate"`.** Template containing `{{message}}`. |
| `model` | `string` | No | — | Optional per-request model override. |

#### Example Request

```bash
curl -X POST http://localhost:3000/send-message \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "type": "chat",
    "message": "Explain how async/await works in Node.js."
  }'
```

#### Success Response (`200 OK`)

```json
{
  "success": true,
  "message": "Message sent successfully",
  "answer": "In Node.js, async/await is syntactic sugar built on top of Promises...",
  "status": 200
}
```

---

### 3. Create Custom Model

Proxies a request to create a custom Modelfile derivative in Ollama and bind it to the active session.

- **URL:** `/create-custom-model`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | — | Active session identifier. |
| `modelName` | `string` | **Yes** | — | Name of the custom model to create in Ollama. |
| `from` | `string` | No | — | Base model name (falls back to `DEFAULT_MODEL` on the agent server). |
| `system` | `string` | No | — | Custom system prompt baked into the model. |
| `parameters` | `object \| string` | No | — | Runtime model parameters (e.g., `temperature`, `top_p`). |

#### Example Request

```bash
curl -X POST http://localhost:3000/create-custom-model \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "modelName": "sql-helper-v1",
    "from": "llama3.2:latest",
    "system": "Only output valid PostgreSQL queries without explanations.",
    "parameters": {
      "temperature": 0.0
    }
  }'
```

#### Success Response (`200 OK`)

```json
{
  "success": true,
  "message": "Model created successfully",
  "status": 200
}
```

---

### 4. Fix / Update Model System

Updates the in-memory `system` prompt and inference `parameters` for an active session on the private agent server.

- **URL:** `/fix-model-system`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | — | Active session identifier. |
| `system` | `string` | No | — | New system prompt applied at index `0` of conversation history. |
| `parameters` | `object` | No | — | Inference parameters merged into subsequent requests. |

#### Example Request

```bash
curl -X POST http://localhost:3000/fix-model-system \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "system": "Act as a concise technical reviewer.",
    "parameters": {
      "temperature": 0.2
    }
  }'
```

#### Success Response (`200 OK`)

```json
{
  "success": true,
  "message": "Model fixed successfully",
  "status": 200
}
```

---

### 5. Consult Expired Session

Checks whether a session is still active or has expired on the private Intelligence Agent server.

- **URL:** `/expired-session-consult`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | — | Session identifier to verify. |

#### Example Request

```bash
curl -X POST http://localhost:3000/expired-session-consult \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  }'
```

#### Success Responses (`200 OK`)

**Expired session:**

```json
{
  "success": true,
  "msg": "A lack of activity has been detected or the administrator has decided to close the session; you must start over.",
  "status": "expired"
}
```

**Active session:**

```json
{
  "success": true,
  "msg": "",
  "status": "active"
}
```

---

### 6. Notify Session Closure with Grace Period

Schedules one or more active sessions for permanent closure after a **10-second grace period** (`10000` ms) and responds immediately with `204 No Content`. If not cancelled via `/closure-cancel` before the timer expires, the gateway calls `POST /api/closure-notify` on the private agent service.

- **URL:** `/closure-notify`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Yes** | — | Array of `sessionId` strings scheduled for deferred closure. |

#### Example Request

```bash
curl -X POST http://localhost:3000/closure-notify \
  -H "Content-Type: application/json" \
  -d '{
    "activeSessionIds": [
      "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
    ]
  }'
```

#### Success Response (`204 No Content`)

Returns HTTP status `204` immediately with an empty response body.

---

### 7. Cancel Pending Session Closure

Cancels active grace-period deletion timers for the specified `sessionId` list, preventing them from being closed on the private agent server.

- **URL:** `/closure-cancel`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Yes** | — | Array of `sessionId` strings whose pending closure timers should be aborted. |

#### Example Request

```bash
curl -X POST http://localhost:3000/closure-cancel \
  -H "Content-Type: application/json" \
  -d '{
    "activeSessionIds": [
      "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
    ]
  }'
```

#### Success Response (`200 OK`)

Returns the subset of session IDs that were still within the 10-second grace period and successfully rescued:

```json
{
  "cancelledIds": [
    "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  ]
}
```

---

### 8. Export Conversation History

Requests the formatted plain-text conversation log from the private agent service, validates that the upstream response is valid JSON, and forwards the downloadable filename and content to the client.

- **URL:** `/export-history`
- **Method:** `POST`

#### Request Body Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | — | Active session identifier whose history will be exported. |

#### Example Request

```bash
curl -X POST http://localhost:3000/export-history \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  }'
```

#### Success Response (`200 OK`)

```json
{
  "success": true,
  "fileName": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000.txt",
  "content": "Session ID: m9x8k2p1-550e8400-e29b-41d4-a716-446655440000\nExported on: 2026-12-29T19:05:00.000Z\n==================================================\n\n[1] USER:\nExplain how async/await works in Node.js.\n\n[2] ASSISTANT:\nIn Node.js, async/await is syntactic sugar built on top of Promises...\n"
}
```

---

## Error Handling & Upstream Propagation

When an error occurs—either in the gateway itself (e.g., network unreachable, non-JSON upstream response) or inside the private Intelligence Agent service—the gateway catches it, extracts the structured JSON `error` and `details` fields if available, and responds with HTTP **`500 Internal Server Error`**:

```json
{
  "success": false,
  "error": "Error in Intelligence Agent Module Failed to send the message",
  "details": "Session has expired"
}
```

| Scenario | `error` Field | `details` Field |
| :--- | :--- | :--- |
| **Upstream Agent Error (JSON)** | Forwarded directly from private agent (`parsedJson.error`) | Forwarded directly from private agent (`parsedJson.details`) |
| **Upstream Non-JSON Error** *(in `/export-history`)* | `"Error in the Agent API Controller Module Failed to export history"` | `"Agent server returned non-JSON (<status>): <snippet>"` |
| **Network / Connection Failure** | Controller-specific fallback message | Underlying Node.js `fetch` / socket error message |



===========================================================================================




# Documentación de la API Gateway (Servidor de Aplicación) — Agente IA

Capa intermedia de tipo **Backend-for-Frontend (BFF) / API Gateway** desarrollada en Node.js y Express. Actúa como proxy seguro entre la aplicación cliente (navegador/frontend) y el **Microservicio Privado de Inteligencia Artificial**, ocultando la infraestructura interna (`HOST_IAGENT`, `PORT_IAGENT`), limpiando los payloads de respuesta y gestionando un **periodo de gracia de 10 segundos** (`GRACE_PERIOD_MS`) para el cierre de sesiones (permitiendo sobrevivir a recargas de página mediante `closure-cancel`).

---

## Tabla de Contenidos

- [Arquitectura y Características Clave](#arquitectura-y-características-clave)
  - [Arquitectura Proxy y Diagramas de Secuencia](#arquitectura-proxy-y-diagramas-de-secuencia)
  - [Mecanismo de Periodo de Gracia y Cancelación de Cierre](#mecanismo-de-periodo-de-gracia-y-cancelación-de-cierre)
- [Variables de Entorno](#variables-de-entorno)
- [Referencia de Endpoints de la API Gateway](#referencia-de-endpoints-de-la-api-gateway)
  - [1. Inicializar Sesión del Agente (`POST /init-agent`)](#1-inicializar-sesión-del-agente)
  - [2. Enviar Mensaje (`POST /send-message`)](#2-enviar-mensaje)
  - [3. Crear Modelo Personalizado (`POST /create-custom-model`)](#3-crear-modelo-personalizado)
  - [4. Configurar / Actualizar System Prompt (`POST /fix-model-system`)](#4-configurar--actualizar-system-prompt)
  - [5. Consultar Estado de Sesión Expirada (`POST /expired-session-consult`)](#5-consultar-estado-de-sesión-expirada)
  - [6. Notificar Cierre de Sesión con Periodo de Gracia (`POST /closure-notify`)](#6-notificar-cierre-de-sesión-con-periodo-de-gracia)
  - [7. Cancelar Cierre Pendiente (`POST /closure-cancel`)](#7-cancelar-cierre-pendiente)
  - [8. Exportar Historial de Conversación (`POST /export-history`)](#8-exportar-historial-de-conversación)
- [Manejo de Errores y Propagación](#manejo-de-errores-y-propagación)

---

## Arquitectura y Características Clave

### Arquitectura Proxy y Diagramas de Secuencia

1. **Aislamiento de Red:** La aplicación cliente se comunica exclusivamente con el servidor de aplicación (`ApiIAgentController`), el cual reenvía internamente las peticiones a `http://${HOST_IAGENT}:${PORT_IAGENT}/api`.
2. **Optimización de Respuestas:** Al reenviar respuestas como `/send-message`, el gateway omite el array completo `history` del servidor y devuelve únicamente los datos esenciales para la interfaz (`answer`, `sessionId`, `status`, etc.).
3. **Cierre Diferido con Periodo de Gracia:** Diseñado para aplicaciones web que disparan eventos `unload` / `pagehide` o `navigator.sendBeacon()`. Al recargar una pestaña, `/closure-notify` programa el cierre en `10.000 ms`, permitiendo que la página recién cargada rescate la sesión llamando a `/closure-cancel`.

#### 1. Flujo Estándar de Reenvío de Peticiones (Proxy)

```mermaid
sequenceDiagram
    autonumber
    actor Navegador as App Cliente / Navegador
    participant Gateway as Servidor App (ApiIAgentController)
    participant Agente as Agente IA Privado (:4500/api)

    Navegador->>Gateway: POST /init-agent { mode?, appName? }
    Note over Gateway: Valores por defecto: mode="NormalDB", appName="NotDefinedApp"
    Gateway->>Agente: POST /api/init-agent
    Agente-->>Gateway: 200 OK { success, sessionId, message }
    Gateway-->>Navegador: 200 OK { success, message, sessionId, status: 200 }

    Navegador->>Gateway: POST /send-message { sessionId, message, type, ... }
    Gateway->>Agente: POST /api/send-message
    Agente-->>Gateway: 200 OK { success, answer, history }
    Note over Gateway: Omite el array history para reducir el tamaño de respuesta
    Gateway-->>Navegador: 200 OK { success, message, answer, status: 200 }
```

#### 2. Flujo de Periodo de Gracia y Recuperación tras Recarga de Página

```mermaid
sequenceDiagram
    autonumber
    actor Navegador as App Cliente / Navegador
    participant Gateway as Servidor App (ApiIAgentController)
    participant Map as pendingClosures (Map)
    participant Agente as Agente IA Privado (:4500/api)

    Navegador->>Gateway: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Gateway->>Map: Programa setTimeout(10.000 ms) para "sess-1"
    Gateway-->>Navegador: 204 No Content (Respuesta inmediata)

    alt El usuario recarga la página antes de 10 segundos
        Navegador->>Gateway: POST /closure-cancel { activeSessionIds: ["sess-1"] }
        Gateway->>Map: clearTimeout("sess-1") y elimina entrada del Map
        Gateway-->>Navegador: 200 OK { cancelledIds: ["sess-1"] }
        Note over Agente: ¡La sesión sigue activa sin interrupciones!
    else Transcurren 10 segundos sin cancelación
        Map->>Gateway: Se dispara el temporizador de gracia
        Gateway->>Agente: POST /api/closure-notify { activeSessionIds: ["sess-1"] }
        Agente-->>Gateway: 204 No Content
        Gateway->>Map: Elimina "sess-1" de pendingClosures
    end
```

### Mecanismo de Periodo de Gracia y Cancelación de Cierre
- **Duración del Periodo de Gracia:** Fijado en `10000` ms (`10` segundos) mediante `GRACE_PERIOD_MS`.
- **Reinicio de Temporizadores:** Si se invoca `/closure-notify` varias veces para un mismo `sessionId`, el temporizador existente se reinicia evitando duplicados.
- **Respuesta Inmediata:** `/closure-notify` responde `204 No Content` de inmediato sin esperar a los 10 segundos ni a la llamada interna al agente, evitando bloquear el cierre de pestaña del navegador.

---

## Variables de Entorno

| Variable | Por Defecto | Descripción |
| :--- | :--- | :--- |
| `HOST_IAGENT` | `127.0.0.1` | Dirección IP o host privado donde se ejecuta el servicio de Agente IA. |
| `PORT_IAGENT` | `4500` | Puerto privado de escucha del servicio de Agente IA. |

---

## Referencia de Endpoints de la API Gateway

Todos los endpoints aceptan `application/json` y utilizan el método HTTP `POST`. *(La ruta base dependerá de cómo montes el router en Express, por ejemplo `/api/agent` o `/ajax`).*

---

### 1. Inicializar Sesión del Agente

Inicializa una nueva sesión reenviando la petición al servicio privado del Agente IA. Si el cliente omite `mode` o `appName`, asigna valores por defecto automáticamente.

- **URL:** `/init-agent`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `mode` | `string` | No | `"NormalDB"` | Modo de ventana de contexto enviado al servicio de IA. |
| `appName` | `string` | No | `"NotDefinedApp"` | Nombre identificador de la aplicación cliente. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/init-agent \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "Normal",
    "appName": "portal-web"
  }'
```

#### Respuesta Exitosa (`200 OK`)

```json
{
  "success": true,
  "message": "Intelligence Agent sucessfully initialized",
  "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
  "status": 200
}
```

---

### 2. Enviar Mensaje

Reenvía un mensaje o *prompt* de generación a una sesión activa y devuelve únicamente la respuesta (`answer`) del modelo, omitiendo el historial completo para reducir el tráfico de red.

- **URL:** `/send-message`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | — | Identificador de sesión activa obtenido en `/init-agent`. |
| `message` | `string` | **Sí** | — | Texto o consulta del usuario (no puede estar vacío). |
| `type` | `string` | **Sí** | — | Tipo de ejecución: `"chat"` o `"generate"`. |
| `promptWrapper` | `string` | **Condicional** | — | **Obligatorio si `type` es `"generate"`.** Plantilla con el marcador `{{message}}`. |
| `model` | `string` | No | — | Permite sobreescribir el modelo en esta petición concreta. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/send-message \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "type": "chat",
    "message": "Explica brevemente cómo funciona async/await en Node.js."
  }'
```

#### Respuesta Exitosa (`200 OK`)

```json
{
  "success": true,
  "message": "Message sent successfully",
  "answer": "En Node.js, async/await es azúcar sintáctico construido sobre Promesas...",
  "status": 200
}
```

---

### 3. Crear Modelo Personalizado

Reenvía la petición para compilar un modelo personalizado en Ollama y asociarlo a la sesión activa.

- **URL:** `/create-custom-model`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | — | Identificador de la sesión activa. |
| `modelName` | `string` | **Sí** | — | Nombre del nuevo modelo personalizado en Ollama. |
| `from` | `string` | No | — | Modelo base (usa `DEFAULT_MODEL` en el servidor privado si se omite). |
| `system` | `string` | No | — | *System prompt* integrado dentro del modelo. |
| `parameters` | `object \| string` | No | — | Parámetros de ejecución del modelo (ej. `temperature`, `top_p`). |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/create-custom-model \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "modelName": "asistente-sql-v1",
    "from": "llama3.2:latest",
    "system": "Devuelve únicamente consultas PostgreSQL válidas sin explicaciones.",
    "parameters": {
      "temperature": 0.0
    }
  }'
```

#### Respuesta Exitosa (`200 OK`)

```json
{
  "success": true,
  "message": "Model created successfully",
  "status": 200
}
```

---

### 4. Configurar / Actualizar System Prompt

Actualiza en memoria el *system prompt* y los parámetros de inferencia de una sesión activa en el servicio privado de IA.

- **URL:** `/fix-model-system`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | — | Identificador de la sesión activa. |
| `system` | `string` | No | — | Nuevo *system prompt* inyectado en el índice `0` del historial. |
| `parameters` | `object` | No | — | Parámetros de inferencia aplicados en futuras peticiones. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/fix-model-system \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000",
    "system": "Actúa como un revisor técnico conciso.",
    "parameters": {
      "temperature": 0.2
    }
  }'
```

#### Respuesta Exitosa (`200 OK`)

```json
{
  "success": true,
  "message": "Model fixed successfully",
  "status": 200
}
```

---

### 5. Consultar Estado de Sesión Expirada

Consulta al servicio privado del Agente IA si una sesión continúa activa o ha expirado.

- **URL:** `/expired-session-consult`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | — | Identificador de la sesión a verificar. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/expired-session-consult \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  }'
```

#### Respuestas Exitosas (`200 OK`)

**Sesión expirada:**

```json
{
  "success": true,
  "msg": "A lack of activity has been detected or the administrator has decided to close the session; you must start over.",
  "status": "expired"
}
```

**Sesión activa:**

```json
{
  "success": true,
  "msg": "",
  "status": "active"
}
```

---

### 6. Notificar Cierre de Sesión con Periodo de Gracia

Programa el cierre definitivo de una o varias sesiones tras un **periodo de gracia de 10 segundos** (`10000` ms) y responde inmediatamente con `204 No Content`. Si no se cancela mediante `/closure-cancel` antes de que venza el temporizador, el gateway enviará `POST /api/closure-notify` al servicio privado de IA.

- **URL:** `/closure-notify`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Sí** | — | Lista de `sessionId` a programar para cierre diferido. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/closure-notify \
  -H "Content-Type: application/json" \
  -d '{
    "activeSessionIds": [
      "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
    ]
  }'
```

#### Respuesta Exitosa (`204 No Content`)

Devuelve código HTTP `204` de forma inmediata sin cuerpo de respuesta.

---

### 7. Cancelar Cierre Pendiente

Cancela los temporizadores de cierre pendientes asociados a los `sessionId` indicados, evitando su eliminación en el servicio privado de IA.

- **URL:** `/closure-cancel`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Sí** | — | Lista de `sessionId` cuyos cierres programados deben abortarse. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/closure-cancel \
  -H "Content-Type: application/json" \
  -d '{
    "activeSessionIds": [
      "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
    ]
  }'
```

#### Respuesta Exitosa (`200 OK`)

Devuelve el listado de identificadores que seguían dentro del periodo de gracia de 10 segundos y fueron rescatados:

```json
{
  "cancelledIds": [
    "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  ]
}
```

---

### 8. Exportar Historial de Conversación

Solicita al servicio privado de IA el historial formateado en texto plano, verifica que la respuesta sea JSON válido y devuelve el nombre de archivo y contenido listos para descarga en el cliente.

- **URL:** `/export-history`
- **Método:** `POST`

#### Parámetros del Body (`JSON`)

| Parámetro | Tipo | Requerido | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | — | Identificador de la sesión activa cuyo historial se desea exportar. |

#### Ejemplo de Petición

```bash
curl -X POST http://localhost:3000/export-history \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000"
  }'
```

#### Respuesta Exitosa (`200 OK`)

```json
{
  "success": true,
  "fileName": "m9x8k2p1-550e8400-e29b-41d4-a716-446655440000.txt",
  "content": "Session ID: m9x8k2p1-550e8400-e29b-41d4-a716-446655440000\nExported on: 2026-12-29T19:05:00.000Z\n==================================================\n\n[1] USER:\nExplica brevemente cómo funciona async/await en Node.js.\n\n[2] ASSISTANT:\nEn Node.js, async/await es azúcar sintáctico construido sobre Promesas...\n"
}
```

---

## Manejo de Errores y Propagación

Cuando ocurre un fallo—ya sea propio del gateway (error de red, respuesta no JSON del servicio interno) o devuelto por el microservicio privado de IA—el controlador captura el error, extrae las propiedades JSON `error` y `details` si están disponibles, y responde con código HTTP **`500 Internal Server Error`**:

```json
{
  "success": false,
  "error": "Error in Intelligence Agent Module Failed to send the message",
  "details": "Session has expired"
}
```

| Escenario | Campo `error` | Campo `details` |
| :--- | :--- | :--- |
| **Error del Agente Privado (JSON)** | Propagado directamente desde el agente privado (`parsedJson.error`) | Propagado directamente desde el agente privado (`parsedJson.details`) |
| **Respuesta No-JSON del Agente** *(en `/export-history`)* | `"Error in the Agent API Controller Module Failed to export history"` | `"Agent server returned non-JSON (<status>): <fragmento>"` |
| **Fallo de Red / Conexión** | Mensaje de error propio del método del controlador | Mensaje nativo del error de socket / `fetch` en Node.js |
