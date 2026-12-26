# Javascript-App-Server-Intelligence-Agent-API-Rest-Access-Controller-Class

# Technical Documentation: `ApiIAgentController` (English)

## 1. Overview
`ApiIAgentController` is a Node.js controller designed to act as an intermediate layer (*API Gateway / Proxy Controller*) between HTTP clients (such as web applications or frontends via AJAX) and a private Artificial Intelligence agent microservice (`PRIVATE_AGENT_URL`).

Its primary responsibilities include:
* Routing and forwarding requests for session initialization, custom AI model creation/tuning, and message inference.
* Managing the session lifecycle using an asynchronous, in-memory deferred closure mechanism with a configurable grace period.
* Standardizing error extraction, parsing, and propagation from the downstream AI agent microservice.

---

## 2. Configuration & Environment Variables

The module reads network configuration from process environment variables (`process.env`), providing fallback defaults for local development:

| Environment Variable | Default Value | Description |
| :--- | :--- | :--- |
| `HOST_IAGENT` | `'127.0.0.1'` | IP address or hostname where the AI agent service is hosted. |
| `PORT_IAGENT` | `'4500'` | TCP port on which the AI agent service is listening. |

### Module-Level Constants
* **`PRIVATE_AGENT_URL`**: Dynamically constructed base URL (`http://${HOST_IAGENT}:${PORT_IAGENT}/api`).
* **`pendingClosures`**: An in-memory `Map<string, NodeJS.Timeout>` instance mapping each `sessionId` to its active closure timer handle.
* **`GRACE_PERIOD_MS`**: Delay in milliseconds before executing permanent session termination (`10000` ms = 10 seconds).

---

## 3. Architecture & Sequence Diagrams (Mermaid)

### 3.1. Synchronous Initialization & Inference Flow
Illustrates the standard request-response lifecycle between the browser, the controller, and the AI microservice.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser / Client
    participant Ctrl as ApiIAgentController
    participant Agent as AI Microservice (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /init-agent { mode, appName }
    Ctrl->>Agent: POST /api/init-agent
    alt Success Response (200 OK)
        Agent-->>Ctrl: 200 OK { sessionId }
        Ctrl-->>Client: 200 OK { success: true, sessionId, status: 200 }
    else Downstream or Network Error (4xx / 5xx / ECONNREFUSED)
        Agent-->>Ctrl: 500 Error { error, details }
        Ctrl->>Ctrl: #isJsonValid(realDetail)
        Ctrl-->>Client: 500 Internal Server Error { success: false, error, details }
    end

    Client->>Ctrl: POST /send-message { sessionId, message, model }
    Ctrl->>Agent: POST /api/send-message
    Agent-->>Ctrl: 200 OK { answer }
    Ctrl-->>Client: 200 OK { success: true, answer, status: 200 }
```

### 3.2. Asynchronous Flow: Permanent Closure After Grace Period (10s)
When a user closes a browser tab, the server responds immediately with `204 No Content` and schedules deferred session cleanup.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser (beforeunload / sendBeacon)
    participant Ctrl as ApiIAgentController
    participant Map as pendingClosures (Map)
    participant Agent as AI Microservice (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: has("sess-1") -> false
    Ctrl->>Map: set("sess-1", timeoutId [10000ms])
    Ctrl-->>Client: 204 No Content (Immediate response)

    Note over Ctrl,Map: 10 seconds elapse without cancellation...

    Map-->>Ctrl: Executes setTimeout callback ("sess-1")
    Ctrl->>Agent: POST /api/closure-notify { activeSessionIds: ["sess-1"] }
    Agent-->>Ctrl: 204 No Content
    Ctrl->>Map: delete("sess-1") (finally block)
```

### 3.3. Asynchronous Flow: Cancellation on Page Reload (< 10s)
If the user reloads the page within the 10-second window, the client aborts the pending termination, preserving the active session state intact.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser (Page Reload)
    participant Ctrl as ApiIAgentController
    participant Map as pendingClosures (Map)
    participant Agent as AI Microservice (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: set("sess-1", timeoutId [10000ms])
    Ctrl-->>Client: 204 No Content

    Note over Client,Ctrl: User reloads the page after 2 seconds (t = 2000ms)

    Client->>Ctrl: POST /closure-cancel { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: has("sess-1") -> true
    Ctrl->>Ctrl: clearTimeout(timeoutId)
    Ctrl->>Map: delete("sess-1")
    Ctrl-->>Client: 200 OK { cancelledIds: ["sess-1"] }

    Note over Ctrl,Agent: No closure request is ever sent to the AI microservice
```

---

## 4. Public Methods Reference

All public methods follow the standard Express/Node.js route handler signature: `async methodName(req, res)`.

### 4.1. `initAgent(req, res)`
Initializes a new session in the Artificial Intelligence agent service.

* **Downstream Endpoint:** `POST ${PRIVATE_AGENT_URL}/init-agent`
* **Request Body (`req.body`):**
  * `mode` *(string, optional)*: Operating mode of the agent. Defaults to `'NormalDB'`.
  * `appName` *(string, optional)*: Identifier name of the client application. Defaults to `'NotDefinedApp'`.
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Intelligence Agent sucessfully initialized",
    "sessionId": "abc-123-xyz",
    "status": 200
  }
  ```
* **Error Response (`500 Internal Server Error`):**
  ```json
  {
    "success": false,
    "error": "Error in the Agent API Controller Module Failed to intialize the agent",
    "details": "..."
  }
  ```

---

### 4.2. `createCustomModel(req, res)`
Creates a custom model in the AI engine bound to an existing session.

* **Downstream Endpoint:** `POST ${PRIVATE_AGENT_URL}/create-custom-model`
* **Request Body (`req.body`):**
  * `sessionId` *(string)*: Unique identifier of the active session.
  * `modelName` *(string)*: Name assigned to the newly created custom model.
  * `from` *(string)*: Base model used as foundation (e.g., `llama3`, `mistral`).
  * `system` *(string)*: System instructions (*System Prompt*) defining the model's persona and rules.
  * `parameters` *(object)*: Model hyperparameters (e.g., `temperature`, `top_p`, `num_ctx`).
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Model created successfully",
    "status": 200
  }
  ```

---

### 4.3. `fixModelSystem(req, res)`
Updates or patches the system instructions and parameters of a model within an active session.

* **Downstream Endpoint:** `POST ${PRIVATE_AGENT_URL}/fix-model-system`
* **Request Body (`req.body`):**
  * `sessionId` *(string)*: Unique identifier of the active session.
  * `system` *(string)*: Updated *System Prompt* to apply.
  * `parameters` *(object)*: Updated model configuration parameters.
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Model fixed successfully",
    "status": 200
  }
  ```

---

### 4.4. `sendMessage(req, res)`
Sends a user prompt/message to the AI agent and returns the generated response.

* **Downstream Endpoint:** `POST ${PRIVATE_AGENT_URL}/send-message`
* **Request Body (`req.body`):**
  * `sessionId` *(string)*: Session identifier.
  * `message` *(string)*: User message content.
  * `type` *(string)*: Query type or processing pipeline identifier.
  * `promptWrapper` *(string | object)*: Formatting wrapper or template applied to the prompt.
  * `model` *(string)*: Specific model name to use for inference.
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Message sent successfully",
    "answer": "Generated response from the agent...",
    "status": 200
  }
  ```

---

### 4.5. `expiredSessionConsult(req, res)`
Queries the expiration status of a specific session on the AI agent service.

* **Downstream Endpoint:** `POST ${PRIVATE_AGENT_URL}/expired-session-consult`
* **Request Body (`req.body`):**
  * `sessionId` *(string)*: Session identifier to check.
* **Success Response (`200 OK`):**
  ```json
  {
    "success": true,
    "msg": "Session status message",
    "status": "active | expired"
  }
  ```

---

### 4.6. `closureNotify(req, res)`
Schedules the deferred closure of a list of sessions after the grace period (`10000` ms) elapses. If a timer already exists for a given `sessionId`, it resets the countdown.

* **Downstream Endpoint (after timeout):** `POST ${PRIVATE_AGENT_URL}/closure-notify`
* **Request Body (`req.body`):**
  * `activeSessionIds` *(Array<string>)*: List of session IDs scheduled for termination.
* **Immediate Client Response:** HTTP `204 No Content` (empty body).
* **Asynchronous Behavior:**
  * Dispatches an individual `fetch` request per `sessionId` with payload `{ activeSessionIds: [sessionId] }`.
  * Safely handles empty `204` responses from the downstream server without throwing JSON parsing errors (`response.status !== 204 ? await response.json().catch(() => ({})) : {}`).
  * Cleans up the in-memory reference via `pendingClosures.delete(sessionId)` inside a `finally` block.

---

### 4.7. `closureCancel(req, res)`
Cancels pending closure timers for the specified sessions, preventing permanent deletion.

* **Downstream Endpoint:** None (100% local in-memory operation).
* **Request Body (`req.body`):**
  * `activeSessionIds` *(Array<string>)*: List of session IDs whose pending termination should be aborted.
* **Success Response (`200 OK`):**
  ```json
  {
    "cancelledIds": ["session-1", "session-2"]
  }
  ```

---

## 5. Private Methods

### 5.1. `#isJsonValid(str)`
Private helper method (ES2022 Private Class Field) that safely checks whether a given string represents a valid JSON object.

* **Parameters:** `str` *(any)* — Value to evaluate.
* **Returns:** `boolean` — Returns `true` only if `str` is of type `string`, parses cleanly via `JSON.parse()`, and evaluates to a non-null object (`typeof result === 'object' && result !== null`).

---

## 6. Error Handling Strategy

All network-facing methods (`initAgent`, `createCustomModel`, `fixModelSystem`, `sendMessage`, `expiredSessionConsult`, `closureNotify`) implement a standardized error extraction pipeline:

1. **Downstream HTTP Failure Detection:** When `!response.ok`, the parsed JSON error body is serialized (`JSON.stringify(data)`) and thrown as an `Error`.
2. **Root Cause Extraction:** Inside the `catch (error)` block, `error.cause ? error.cause.message : error.message` is evaluated to capture both low-level network errors (e.g., `ECONNREFUSED` from Node's Undici `fetch`) and serialized application errors.
3. **Structured JSON Unwrapping:** Using `this.#isJsonValid(realDetail)`, if the error message originates from a structured JSON response sent by the AI microservice, `parsedJson.error` and `parsedJson.details` are extracted and forwarded to the client in an HTTP `500` response.

---

## 7. Unit Tests (Node.js Native Test Runner)

Below is a comprehensive unit test suite built with Node's native `node:test` and `node:assert` modules (zero external dependencies, compatible with Node.js 18+), leveraging `mock.timers` to deterministically test the 10-second Grace Period without real delays.

Save this file as `ApiIAgentController.test.js` and run it via `node --test ApiIAgentController.test.js`:

```javascript
const { describe, it, beforeEach, afterEach, mock } = require('node:test');
const assert = require('node:assert/strict');
const ApiIAgentController = require('./ApiIAgentController');

// Helper to mock Express req and res objects
function createMockHttp(body = {}) {
    const req = { body };
    const res = {
        statusCode: null,
        body: null,
        status(code) {
            this.statusCode = code;
            return this;
        },
        json(payload) {
            this.body = payload;
            return this;
        },
        sendStatus(code) {
            this.statusCode = code;
            return this;
        }
    };
    return { req, res };
}

describe('ApiIAgentController - Unit Test Suite', () => {
    let controller;
    let fetchMock;

    beforeEach(() => {
        controller = new ApiIAgentController();
        // Mock global fetch
        fetchMock = mock.method(global, 'fetch');
    });

    afterEach(() => {
        mock.restoreAll();
    });

    describe('initAgent()', () => {
        it('should initialize the agent with default values and return 200', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: true,
                status: 200,
                json: async () => ({ sessionId: 'sess-999' })
            }));

            const { req, res } = createMockHttp({});
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 200);
            assert.deepEqual(res.body, {
                success: true,
                message: 'Intelligence Agent sucessfully initialized',
                sessionId: 'sess-999',
                status: 200
            });

            // Verify default payload sent to microservice
            const [url, options] = fetchMock.mock.calls[0].arguments;
            assert.match(url, /\/api\/init-agent$/);
            assert.deepEqual(JSON.parse(options.body), {
                mode: 'NormalDB',
                appName: 'NotDefinedApp'
            });
        });

        it('should unwrap structured JSON errors from the microservice and return 500', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: false,
                status: 400,
                json: async () => ({
                    error: 'Invalid mode',
                    details: 'Mode XYZ is not supported'
                })
            }));

            const { req, res } = createMockHttp({ mode: 'XYZ' });
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 500);
            assert.deepEqual(res.body, {
                success: false,
                error: 'Invalid mode',
                details: 'Mode XYZ is not supported'
            });
        });

        it('should extract error.cause on low-level network failures (e.g., ECONNREFUSED)', async () => {
            const networkError = new TypeError('fetch failed', {
                cause: new Error('connect ECONNREFUSED 127.0.0.1:4500')
            });
            fetchMock.mock.mockImplementationOnce(async () => {
                throw networkError;
            });

            const { req, res } = createMockHttp({});
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 500);
            assert.equal(res.body.success, false);
            assert.equal(res.body.details, 'connect ECONNREFUSED 127.0.0.1:4500');
        });
    });

    describe('sendMessage()', () => {
        it('should forward the prompt and return the agent answer', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: true,
                status: 200,
                json: async () => ({ answer: 'Hello! How can I assist you?' })
            }));

            const payload = {
                sessionId: 'sess-1',
                message: 'Hello',
                type: 'chat',
                promptWrapper: 'default',
                model: 'llama3'
            };
            const { req, res } = createMockHttp(payload);
            await controller.sendMessage(req, res);

            assert.equal(res.statusCode, 200);
            assert.equal(res.body.answer, 'Hello! How can I assist you?');
        });
    });

    describe('Session Lifecycle: closureNotify() & closureCancel() [Grace Period]', () => {
        beforeEach(() => {
            // Enable Fake Timers
            mock.timers.enable({ apis: ['setTimeout'] });
        });

        afterEach(() => {
            mock.timers.reset();
        });

        it('should respond 204 immediately and terminate session after 10 seconds', async () => {
            fetchMock.mock.mockImplementation(async () => ({
                ok: true,
                status: 204
            }));

            const { req, res } = createMockHttp({ activeSessionIds: ['sess-A'] });
            await controller.closureNotify(req, res);

            // 1. Immediate HTTP 204 response without blocking on timer
            assert.equal(res.statusCode, 204);
            assert.equal(fetchMock.mock.calls.length, 0);

            // 2. Advance 9.9 seconds: downstream call must NOT have fired yet
            mock.timers.tick(9900);
            assert.equal(fetchMock.mock.calls.length, 0);

            // 3. Advance 100ms more (total 10000ms): triggers permanent closure
            mock.timers.tick(100);
            // Flush microtask queue for async callback inside setTimeout
            await new Promise(setImmediate);

            assert.equal(fetchMock.mock.calls.length, 1);
            const [url, options] = fetchMock.mock.calls[0].arguments;
            assert.match(url, /\/api\/closure-notify$/);
            assert.deepEqual(JSON.parse(options.body), { activeSessionIds: ['sess-A'] });
        });

        it('should abort closure if closureCancel is called within the 10-second window', async () => {
            const { req: reqNotify, res: resNotify } = createMockHttp({
                activeSessionIds: ['sess-B', 'sess-C']
            });
            await controller.closureNotify(reqNotify, resNotify);
            assert.equal(resNotify.statusCode, 204);

            // Advance 4 seconds
            mock.timers.tick(4000);

            // Cancel only 'sess-B'
            const { req: reqCancel, res: resCancel } = createMockHttp({
                activeSessionIds: ['sess-B', 'non-existent-id']
            });
            await controller.closureCancel(reqCancel, resCancel);

            assert.equal(resCancel.statusCode, 200);
            assert.deepEqual(resCancel.body, { cancelledIds: ['sess-B'] });

            // Advance 7 more seconds (total 11s): only 'sess-C' should be closed
            mock.timers.tick(7000);
            await new Promise(setImmediate);

            assert.equal(fetchMock.mock.calls.length, 1);
            const [, options] = fetchMock.mock.calls[0].arguments;
            assert.deepEqual(JSON.parse(options.body), { activeSessionIds: ['sess-C'] });
        });

        it('should reset the countdown if closureNotify is called twice for the same ID', async () => {
            const { req, res } = createMockHttp({ activeSessionIds: ['sess-reset'] });

            // First notification at t = 0
            await controller.closureNotify(req, res);

            // Advance 8 seconds (2s remaining)
            mock.timers.tick(8000);
            assert.equal(fetchMock.mock.calls.length, 0);

            // Second notification at t = 8s (resets timer to +10s -> t = 18s)
            await controller.closureNotify(req, res);

            // Advance 5 seconds (t = 13s): would have fired if not reset
            mock.timers.tick(5000);
            await new Promise(setImmediate);
            assert.equal(fetchMock.mock.calls.length, 0);

            // Advance 5 more seconds (t = 18s): fires now
            mock.timers.tick(5000);
            await new Promise(setImmediate);
            assert.equal(fetchMock.mock.calls.length, 1);
        });
    });
});
```

---

## 8. Express Integration Example

```javascript
const express = require('express');
const ApiIAgentController = require('./ApiIAgentController');

const app = express();
app.use(express.json());

const agentController = new ApiIAgentController();

// Route bindings (use arrow functions or .bind() to preserve class 'this' context)
app.post('/api/agent/init', (req, res) => agentController.initAgent(req, res));
app.post('/api/agent/create-model', (req, res) => agentController.createCustomModel(req, res));
app.post('/api/agent/fix-model', (req, res) => agentController.fixModelSystem(req, res));
app.post('/api/agent/message', (req, res) => agentController.sendMessage(req, res));
app.post('/api/agent/session-status', (req, res) => agentController.expiredSessionConsult(req, res));
app.post('/api/agent/closure-notify', (req, res) => agentController.closureNotify(req, res));
app.post('/api/agent/closure-cancel', (req, res) => agentController.closureCancel(req, res));

app.listen(3000, () => console.log('API Server listening on port 3000'));
```

> **Important Note on `this` Binding:** Because public methods invoke `this.#isJsonValid(...)`, passing method references directly to Express (e.g., `app.post('/path', agentController.initAgent)`) will lose the class instance context and throw a `TypeError` when accessing the private field `#isJsonValid`. Always wrap calls in arrow functions or bind them explicitly.

---

## 9. Production & Scalability Considerations
* **In-Memory State (`pendingClosures`):** Storing active timers in a local `Map` restricts this controller to a **single-process deployment**. If scaled horizontally across multiple Node.js instances (e.g., PM2 cluster mode or Kubernetes replicas) without sticky sessions, a `closureCancel` request may hit a different worker than the one holding the `setTimeout` handle. For distributed environments, migrate the delayed job queue to Redis (e.g., BullMQ or Redis Keyspace Notifications).
* **Node.js Runtime Requirements:** Relies on native global `fetch`, ES2022 private class methods (`#`), and `node:test`, requiring **Node.js v18.0.0 or higher** (v20+ recommended for full `mock.timers` stability).


================================================================================

# Documentación Técnica: `ApiIAgentController` (Español)

## 1. Descripción General
`ApiIAgentController` es un controlador de Node.js diseñado para actuar como capa intermedia (*API Gateway / Proxy Controller*) entre clientes HTTP (como aplicaciones web o frontends mediante AJAX) y un microservicio privado de agente de inteligencia artificial (`PRIVATE_AGENT_URL`).

Sus principales responsabilidades incluyen:
* Enrutar y validar peticiones de inicialización de sesión, creación/ajuste de modelos de IA y envío de mensajes.
* Gestionar el ciclo de vida de las sesiones mediante un mecanismo asíncrono de cierre diferido con período de gracia (*Grace Period*) en memoria.
* Estandarizar el manejo y propagación de errores provenientes del servicio de agente de inteligencia artificial.

---

## 2. Configuración y Variables de Entorno

El módulo lee la configuración de red desde las variables de entorno del proceso (`process.env`), proporcionando valores por defecto para desarrollo local:

| Variable de Entorno | Valor por Defecto | Descripción |
| :--- | :--- | :--- |
| `HOST_IAGENT` | `'127.0.0.1'` | Dirección IP o nombre de host donde se ejecuta el servicio del agente IA. |
| `PORT_IAGENT` | `'4500'` | Puerto TCP en el que escucha el servicio del agente IA. |

### Constantes Internas del Módulo
* **`PRIVATE_AGENT_URL`**: URL base construida dinámicamente (`http://${HOST_IAGENT}:${PORT_IAGENT}/api`).
* **`pendingClosures`**: Instancia de `Map<string, NodeJS.Timeout>` almacenada en memoria que mapea cada `sessionId` con el identificador de su temporizador de cierre activo.
* **`GRACE_PERIOD_MS`**: Tiempo de espera en milisegundos antes de ejecutar el cierre definitivo de una sesión (`10000` ms = 10 segundos).

---

## 3. Arquitectura y Diagramas de Secuencia (Mermaid)

### 3.1. Flujo Síncrono de Inicialización e Inferencia
Muestra la interacción estándar de petición-respuesta entre el navegador, el controlador y el microservicio de IA.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Navegador / Cliente
    participant Ctrl as ApiIAgentController
    participant Agent as Microservicio IA (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /init-agent { mode, appName }
    Ctrl->>Agent: POST /api/init-agent
    alt Respuesta Exitosa (200 OK)
        Agent-->>Ctrl: 200 OK { sessionId }
        Ctrl-->>Client: 200 OK { success: true, sessionId, status: 200 }
    else Error Remoto o Red (4xx / 5xx / ECONNREFUSED)
        Agent-->>Ctrl: 500 Error { error, details }
        Ctrl->>Ctrl: #isJsonValid(realDetail)
        Ctrl-->>Client: 500 Internal Server Error { success: false, error, details }
    end

    Client->>Ctrl: POST /send-message { sessionId, message, model }
    Ctrl->>Agent: POST /api/send-message
    Agent-->>Ctrl: 200 OK { answer }
    Ctrl-->>Client: 200 OK { success: true, answer, status: 200 }
```

### 3.2. Flujo Asíncrono: Cierre Definitivo tras *Grace Period* (10s)
Cuando el usuario cierra la pestaña, el servidor responde inmediatamente con `204 No Content` y programa la eliminación diferida.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Navegador (beforeunload / sendBeacon)
    participant Ctrl as ApiIAgentController
    participant Map as pendingClosures (Map)
    participant Agent as Microservicio IA (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: has("sess-1") -> false
    Ctrl->>Map: set("sess-1", timeoutId [10000ms])
    Ctrl-->>Client: 204 No Content (Respuesta inmediata)

    Note over Ctrl,Map: Transcurren 10 segundos sin cancelación...

    Map-->>Ctrl: Ejecuta callback de setTimeout("sess-1")
    Ctrl->>Agent: POST /api/closure-notify { activeSessionIds: ["sess-1"] }
    Agent-->>Ctrl: 204 No Content
    Ctrl->>Map: delete("sess-1") (Bloque finally)
```

### 3.3. Flujo Asíncrono: Cancelación por Recarga de Página (< 10s)
Si el usuario recarga la página dentro de la ventana de 10 segundos, el cliente aborta el cierre pendiente preservando la sesión intacta.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Navegador (Recarga de página)
    participant Ctrl as ApiIAgentController
    participant Map as pendingClosures (Map)
    participant Agent as Microservicio IA (PRIVATE_AGENT_URL)

    Client->>Ctrl: POST /closure-notify { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: set("sess-1", timeoutId [10000ms])
    Ctrl-->>Client: 204 No Content

    Note over Client,Ctrl: El usuario recarga a los 2 segundos (t = 2000ms)

    Client->>Ctrl: POST /closure-cancel { activeSessionIds: ["sess-1"] }
    Ctrl->>Map: has("sess-1") -> true
    Ctrl->>Ctrl: clearTimeout(timeoutId)
    Ctrl->>Map: delete("sess-1")
    Ctrl-->>Client: 200 OK { cancelledIds: ["sess-1"] }

    Note over Ctrl,Agent: Nunca se envía cierre al microservicio IA
```

---

## 4. Referencia de Métodos Públicos

Todos los métodos públicos siguen la firma estándar de controladores Express/Node.js: `async methodName(req, res)`.

### 4.1. `initAgent(req, res)`
Inicializa una nueva sesión en el servicio de inteligencia artificial.

* **Endpoint remoto:** `POST ${PRIVATE_AGENT_URL}/init-agent`
* **Cuerpo de la petición (`req.body`):**
  * `mode` *(string, opcional)*: Modo de operación del agente. Por defecto: `'NormalDB'`.
  * `appName` *(string, opcional)*: Nombre identificador de la aplicación cliente. Por defecto: `'NotDefinedApp'`.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Intelligence Agent sucessfully initialized",
    "sessionId": "abc-123-xyz",
    "status": 200
  }
  ```
* **Respuesta de error (`500 Internal Server Error`):**
  ```json
  {
    "success": false,
    "error": "Error in the Agent API Controller Module Failed to intialize the agent",
    "details": "..."
  }
  ```

---

### 4.2. `createCustomModel(req, res)`
Crea un modelo personalizado en el motor de IA asociado a una sesión existente.

* **Endpoint remoto:** `POST ${PRIVATE_AGENT_URL}/create-custom-model`
* **Cuerpo de la petición (`req.body`):**
  * `sessionId` *(string)*: Identificador único de la sesión activa.
  * `modelName` *(string)*: Nombre asignado al nuevo modelo personalizado.
  * `from` *(string)*: Modelo base sobre el cual se construye (ej. `llama3`, `mistral`, etc.).
  * `system` *(string)*: Instrucciones de sistema (*System Prompt*) que definen el comportamiento del modelo.
  * `parameters` *(object)*: Hiperparámetros del modelo (ej. `temperature`, `top_p`, `num_ctx`).
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Model created successfully",
    "status": 200
  }
  ```

---

### 4.3. `fixModelSystem(req, res)`
Actualiza o corrige las instrucciones de sistema y parámetros de un modelo en una sesión activa.

* **Endpoint remoto:** `POST ${PRIVATE_AGENT_URL}/fix-model-system`
* **Cuerpo de la petición (`req.body`):**
  * `sessionId` *(string)*: Identificador único de la sesión activa.
  * `system` *(string)*: Nuevo *System Prompt* a aplicar.
  * `parameters` *(object)*: Nuevos parámetros de configuración del modelo.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Model fixed successfully",
    "status": 200
  }
  ```

---

### 4.4. `sendMessage(req, res)`
Envía un mensaje o consulta al agente IA y devuelve la respuesta generada.

* **Endpoint remoto:** `POST ${PRIVATE_AGENT_URL}/send-message`
* **Cuerpo de la petición (`req.body`):**
  * `sessionId` *(string)*: Identificador de la sesión.
  * `message` *(string)*: Contenido del mensaje del usuario.
  * `type` *(string)*: Tipo de consulta o flujo de procesamiento.
  * `promptWrapper` *(string | object)*: Plantilla o envoltorio de formato para el prompt.
  * `model` *(string)*: Nombre del modelo específico a utilizar para inferencia.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "message": "Message sent successfully",
    "answer": "Respuesta generada por el agente...",
    "status": 200
  }
  ```

---

### 4.5. `expiredSessionConsult(req, res)`
Consulta el estado de expiración de una sesión específica en el servicio del agente.

* **Endpoint remoto:** `POST ${PRIVATE_AGENT_URL}/expired-session-consult`
* **Cuerpo de la petición (`req.body`):**
  * `sessionId` *(string)*: Identificador de la sesión a verificar.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "success": true,
    "msg": "Estado de la sesión",
    "status": "active | expired"
  }
  ```

---

### 4.6. `closureNotify(req, res)`
Programa el cierre diferido de una lista de sesiones tras cumplirse el período de gracia (`10000` ms). Si ya existía un temporizador para un `sessionId`, lo reinicia.

* **Endpoint remoto (tras el *timeout*):** `POST ${PRIVATE_AGENT_URL}/closure-notify`
* **Cuerpo de la petición (`req.body`):**
  * `activeSessionIds` *(Array<string>)*: Lista de IDs de sesión candidatos a cierre.
* **Respuesta inmediata al cliente:** HTTP `204 No Content` (sin cuerpo).
* **Comportamiento asíncrono:**
  * Ejecuta `fetch` individual por cada `sessionId` enviando `{ activeSessionIds: [sessionId] }`.
  * Maneja respuestas `204` vacías del servidor remoto sin lanzar errores de parseo JSON (`response.status !== 204 ? await response.json().catch(() => ({})) : {}`).
  * Limpia la referencia en `pendingClosures.delete(sessionId)` en el bloque `finally`.

---

### 4.7. `closureCancel(req, res)`
Cancela los temporizadores de cierre pendientes para las sesiones indicadas, evitando su eliminación definitiva.

* **Endpoint remoto:** Ninguno (operación 100% local en memoria).
* **Cuerpo de la petición (`req.body`):**
  * `activeSessionIds` *(Array<string>)*: Lista de IDs de sesión cuya eliminación debe abortarse.
* **Respuesta exitosa (`200 OK`):**
  ```json
  {
    "cancelledIds": ["session-1", "session-2"]
  }
  ```

---

## 5. Métodos Privados

### 5.1. `#isJsonValid(str)`
Método privado (ES2022 Private Class Field) que verifica de forma segura si una cadena de texto representa un objeto JSON válido.

* **Parámetros:** `str` *(any)* — Valor a evaluar.
* **Retorno:** `boolean` — Devuelve `true` únicamente si `str` es un `string`, puede parsearse con `JSON.parse()` sin excepciones, y el resultado es un objeto no nulo (`typeof result === 'object' && result !== null`).

---

## 6. Estrategia de Manejo de Errores

Los métodos que realizan llamadas de red (`initAgent`, `createCustomModel`, `fixModelSystem`, `sendMessage`, `expiredSessionConsult`, `closureNotify`) implementan un patrón uniforme de extracción de errores:

1. **Detección de error HTTP remoto:** Si `!response.ok`, se serializa el cuerpo de respuesta (`JSON.stringify(data)`) y se lanza como `new Error(...)`.
2. **Extracción de causa raíz:** En el bloque `catch (error)`, se inspecciona `error.cause ? error.cause.message : error.message` para capturar tanto errores de red de bajo nivel (ej. `ECONNREFUSED` en Node `fetch` / Undici) como errores lógicos serializados.
3. **Parseo inteligente:** Mediante `this.#isJsonValid(realDetail)`, si el error proviene de una respuesta JSON estructurada del microservicio IA, se extraen las propiedades `parsedJson.error` y `parsedJson.details` para preservar el diagnóstico original al responder con estado HTTP `500`.

---

## 7. Pruebas Unitarias (Node.js Native Test Runner)

A continuación se proporciona una suite completa de pruebas unitarias utilizando el módulo nativo `node:test` y `node:assert` (sin dependencias externas, compatible con Node.js 18+), empleando `mock.timers` para validar el *Grace Period* de 10 segundos de forma instantánea.

Guarda este código como `ApiIAgentController.test.js` y ejecútalo con `node --test ApiIAgentController.test.js`:

```javascript
const { describe, it, beforeEach, afterEach, mock } = require('node:test');
const assert = require('node:assert/strict');
const ApiIAgentController = require('./ApiIAgentController');

// Helper para simular objetos req y res de Express
function createMockHttp(body = {}) {
    const req = { body };
    const res = {
        statusCode: null,
        body: null,
        status(code) {
            this.statusCode = code;
            return this;
        },
        json(payload) {
            this.body = payload;
            return this;
        },
        sendStatus(code) {
            this.statusCode = code;
            return this;
        }
    };
    return { req, res };
}

describe('ApiIAgentController - Suite de Pruebas Unitarias', () => {
    let controller;
    let fetchMock;

    beforeEach(() => {
        controller = new ApiIAgentController();
        // Mock global de fetch
        fetchMock = mock.method(global, 'fetch');
    });

    afterEach(() => {
        mock.restoreAll();
    });

    describe('initAgent()', () => {
        it('debe inicializar el agente con valores por defecto y devolver 200', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: true,
                status: 200,
                json: async () => ({ sessionId: 'sess-999' })
            }));

            const { req, res } = createMockHttp({});
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 200);
            assert.deepEqual(res.body, {
                success: true,
                message: 'Intelligence Agent sucessfully initialized',
                sessionId: 'sess-999',
                status: 200
            });

            // Verificar payload por defecto enviado al microservicio
            const [url, options] = fetchMock.mock.calls[0].arguments;
            assert.match(url, /\/api\/init-agent$/);
            assert.deepEqual(JSON.parse(options.body), {
                mode: 'NormalDB',
                appName: 'NotDefinedApp'
            });
        });

        it('debe parsear errores JSON estructurados del microservicio y devolver 500', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: false,
                status: 400,
                json: async () => ({
                    error: 'Invalid mode',
                    details: 'Mode XYZ is not supported'
                })
            }));

            const { req, res } = createMockHttp({ mode: 'XYZ' });
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 500);
            assert.deepEqual(res.body, {
                success: false,
                error: 'Invalid mode',
                details: 'Mode XYZ is not supported'
            });
        });

        it('debe capturar error.cause en fallos de red (ej. ECONNREFUSED)', async () => {
            const networkError = new TypeError('fetch failed', {
                cause: new Error('connect ECONNREFUSED 127.0.0.1:4500')
            });
            fetchMock.mock.mockImplementationOnce(async () => {
                throw networkError;
            });

            const { req, res } = createMockHttp({});
            await controller.initAgent(req, res);

            assert.equal(res.statusCode, 500);
            assert.equal(res.body.success, false);
            assert.equal(res.body.details, 'connect ECONNREFUSED 127.0.0.1:4500');
        });
    });

    describe('sendMessage()', () => {
        it('debe reenviar el mensaje y retornar la respuesta del agente', async () => {
            fetchMock.mock.mockImplementationOnce(async () => ({
                ok: true,
                status: 200,
                json: async () => ({ answer: 'Hola, ¿en qué puedo ayudarte?' })
            }));

            const payload = {
                sessionId: 'sess-1',
                message: 'Hola',
                type: 'chat',
                promptWrapper: 'default',
                model: 'llama3'
            };
            const { req, res } = createMockHttp(payload);
            await controller.sendMessage(req, res);

            assert.equal(res.statusCode, 200);
            assert.equal(res.body.answer, 'Hola, ¿en qué puedo ayudarte?');
        });
    });

    describe('Ciclo de Vida de Sesión: closureNotify() y closureCancel() [Grace Period]', () => {
        beforeEach(() => {
            // Activar temporizadores simulados (Fake Timers)
            mock.timers.enable({ apis: ['setTimeout'] });
        });

        afterEach(() => {
            mock.timers.reset();
        });

        it('debe responder 204 de inmediato y cerrar la sesión tras 10 segundos', async () => {
            fetchMock.mock.mockImplementation(async () => ({
                ok: true,
                status: 204
            }));

            const { req, res } = createMockHttp({ activeSessionIds: ['sess-A'] });
            await controller.closureNotify(req, res);

            // 1. Respuesta inmediata sin esperar al timer
            assert.equal(res.statusCode, 204);
            assert.equal(fetchMock.mock.calls.length, 0);

            // 2. Avanzar 9.9 segundos: aún NO debe haberse llamado al microservicio
            mock.timers.tick(9900);
            assert.equal(fetchMock.mock.calls.length, 0);

            // 3. Avanzar 100 ms más (total 10000 ms): se dispara el cierre definitivo
            mock.timers.tick(100);
            // Esperar resolución de la microtarea async dentro de setTimeout
            await new Promise(setImmediate);

            assert.equal(fetchMock.mock.calls.length, 1);
            const [url, options] = fetchMock.mock.calls[0].arguments;
            assert.match(url, /\/api\/closure-notify$/);
            assert.deepEqual(JSON.parse(options.body), { activeSessionIds: ['sess-A'] });
        });

        it('debe cancelar el cierre si se invoca closureCancel antes de los 10 segundos', async () => {
            const { req: reqNotify, res: resNotify } = createMockHttp({
                activeSessionIds: ['sess-B', 'sess-C']
            });
            await controller.closureNotify(reqNotify, resNotify);
            assert.equal(resNotify.statusCode, 204);

            // Avanzar 4 segundos
            mock.timers.tick(4000);

            // Cancelar solo 'sess-B'
            const { req: reqCancel, res: resCancel } = createMockHttp({
                activeSessionIds: ['sess-B', 'sess-inexistente']
            });
            await controller.closureCancel(reqCancel, resCancel);

            assert.equal(resCancel.statusCode, 200);
            assert.deepEqual(resCancel.body, { cancelledIds: ['sess-B'] });

            // Avanzar otros 7 segundos (total 11s): solo 'sess-C' debe cerrarse
            mock.timers.tick(7000);
            await new Promise(setImmediate);

            assert.equal(fetchMock.mock.calls.length, 1);
            const [, options] = fetchMock.mock.calls[0].arguments;
            assert.deepEqual(JSON.parse(options.body), { activeSessionIds: ['sess-C'] });
        });

        it('debe reiniciar el temporizador si closureNotify se llama dos veces para el mismo ID', async () => {
            const { req, res } = createMockHttp({ activeSessionIds: ['sess-reset'] });

            // Primera notificación en t = 0
            await controller.closureNotify(req, res);

            // Avanzar 8 segundos (faltan 2s)
            mock.timers.tick(8000);
            assert.equal(fetchMock.mock.calls.length, 0);

            // Segunda notificación en t = 8s (reinicia contador a otros 10s -> t = 18s)
            await controller.closureNotify(req, res);

            // Avanzar 5 segundos (t = 13s): si no se hubiera reiniciado, ya habría disparado
            mock.timers.tick(5000);
            await new Promise(setImmediate);
            assert.equal(fetchMock.mock.calls.length, 0);

            // Avanzar 5 segundos más (t = 18s): ahora sí dispara
            mock.timers.tick(5000);
            await new Promise(setImmediate);
            assert.equal(fetchMock.mock.calls.length, 1);
        });
    });
});
```

---

## 8. Ejemplo de Integración con Express

```javascript
const express = require('express');
const ApiIAgentController = require('./ApiIAgentController');

const app = express();
app.use(express.json());

const agentController = new ApiIAgentController();

// Definición de rutas (uso de .bind o arrow functions para preservar el contexto 'this' de la clase)
app.post('/api/agent/init', (req, res) => agentController.initAgent(req, res));
app.post('/api/agent/create-model', (req, res) => agentController.createCustomModel(req, res));
app.post('/api/agent/fix-model', (req, res) => agentController.fixModelSystem(req, res));
app.post('/api/agent/message', (req, res) => agentController.sendMessage(req, res));
app.post('/api/agent/session-status', (req, res) => agentController.expiredSessionConsult(req, res));
app.post('/api/agent/closure-notify', (req, res) => agentController.closureNotify(req, res));
app.post('/api/agent/closure-cancel', (req, res) => agentController.closureCancel(req, res));

app.listen(3000, () => console.log('Servidor API escuchando en puerto 3000'));
```

> **Nota importante sobre el contexto `this`:** Dado que los métodos públicos invocan `this.#isJsonValid(...)`, al registrar los métodos como callbacks en Express se debe usar una función flecha `(req, res) => controller.metodo(req, res)` o enlazar el contexto con `.bind(controller)`. Pasar `controller.initAgent` directamente provocará un `TypeError` al intentar acceder al campo privado `#isJsonValid`.

---

## 9. Consideraciones de Producción y Escalabilidad
* **Estado en memoria (`pendingClosures`):** Al almacenar los temporizadores en un `Map` local en memoria, este controlador está diseñado para ejecutarse en una **única instancia de proceso**. Si se despliega en un clúster (PM2) o múltiples contenedores detrás de un balanceador de carga sin *Sticky Sessions*, una petición `closureCancel` podría llegar a una instancia distinta a la que recibió `closureNotify`. Para entornos distribuidos, se recomienda migrar esta cola de retardo a Redis (usando *Keyspace Notifications* o BullMQ).
* **Requisitos de Node.js:** Utiliza la API nativa `fetch`, campos privados de clase (`#`) y `node:test`, por lo que requiere **Node.js v18.0.0 o superior** (v20+ recomendado para estabilidad completa de `mock.timers`).
