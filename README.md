# NodeJS-Intelligence-Agent-API-Gateway-Controller-Class

# 🤖 Intelligence Agent REST API

A Node.js + Express REST API gateway designed to manage the lifecycle, dynamic model configuration, messaging, and session expiration of a private AI Agent backend service.

It features a built-in **10-second grace period mechanism** for browser tab closures and page reloads, preventing accidental loss of active AI sessions while ensuring automatic resource cleanup on the backend.

---

## ✨ Key Features

* **Session Lifecycle Management:** Initializes isolated AI agent sessions (`NormalDB` or custom modes) scoped to specific applications.
* **Dynamic Model Customization:** Allows on-the-fly creation of custom models (`create-custom-model`) and live updates to system prompts and model parameters (`fix-model-system`).
* **Smart Tab-Closure Grace Period:** Uses an in-memory timer map (`pendingClosures`) to delay permanent session deletion by **10 seconds** when a user closes or refreshes a browser tab, allowing seamless session recovery if the user returns in time.
* **Conversation History Export:** Retrieves formatted chat logs ready for client-side download.
* **Standardized Error Handling:** Safely proxies JSON responses from the upstream private AI service and normalizes upstream or network errors into structured HTTP `500` payloads.

---

## 🏗️ Architecture & Grace Period Workflow

When a user refreshes the page or closes a browser tab, frontend `beforeunload` / `pagehide` events trigger `/closure-notify`. Instead of immediately destroying the session, the gateway holds the deletion for **10 seconds**. If the page reloads within that window, `/closure-cancel` aborts the timer and preserves the session:

```mermaid
sequenceDiagram
    autonumber
    actor Browser as Client Browser
    participant API as Node.js Express Gateway
    participant Timers as pendingClosures (10s TTL)
    participant Backend as Private AI Agent (:4500)

    Note over Browser, Backend: 1. Session Initialization & Chat
    Browser->>API: POST /init-agent { mode, appName }
    API->>Backend: Forward /api/init-agent
    Backend-->>API: { sessionId }
    API-->>Browser: 200 OK { sessionId }

    Browser->>API: POST /send-message { sessionId, message }
    API->>Backend: Forward /api/send-message
    Backend-->>API: { answer }
    API-->>Browser: 200 OK { answer }

    Note over Browser, Timers: 2. Page Reload / Tab Closure
    Browser->>API: POST /closure-notify { activeSessionIds, immediate: false }
    API->>Timers: Start 10s countdown timer
    API-->>Browser: 204 No Content

    alt User reloads page within 10 seconds
        Browser->>API: POST /closure-cancel { activeSessionIds }
        API->>Timers: clearTimeout(sessionId)
        API-->>Browser: 200 OK { cancelledIds: [sessionId] }
    else 10 seconds elapse (Tab actually closed)
        Timers->>API: Timer expires
        API->>Backend: POST /api/closure-notify { activeSessionIds }
        Backend-->>API: Session permanently destroyed
    end
```

---

## 💻 Client Integration Example (JavaScript `fetch` & `sendBeacon`)

Below is an example showing how to initialize an agent, send messages, and handle browser tab reloads/closures gracefully:

```javascript
const BASE_URL = 'http://localhost:3000';

// 1. Initialize a new session (or recover existing session on page load)
async function initOrRecoverSession() {
  const savedId = sessionStorage.getItem('agentSessionId');

  if (savedId) {
    const cancelRes = await fetch(`${BASE_URL}/closure-cancel`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ activeSessionIds: [savedId] })
    });
    const { cancelledIds } = await cancelRes.json();

    if (cancelledIds.includes(savedId)) {
      console.log('Session recovered:', savedId);
      return savedId;
    }
  }

  const res = await fetch(`${BASE_URL}/init-agent`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ mode: 'NormalDB', appName: 'MyWebApp' })
  });
  const data = await res.json();
  sessionStorage.setItem('agentSessionId', data.sessionId);
  return data.sessionId;
}

// 2. Send a message to the AI Agent
async function askAgent(sessionId, message) {
  const res = await fetch(`${BASE_URL}/send-message`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ sessionId, message, type: 'chat' })
  });
  if (!res.ok) throw new Error((await res.json()).error);
  const { answer } = await res.json();
  return answer;
}

// 3. Notify gateway when tab closes or refreshes (10s grace period)
window.addEventListener('pagehide', () => {
  const sessionId = sessionStorage.getItem('agentSessionId');
  if (!sessionId) return;

  const blob = new Blob(
    [JSON.stringify({ activeSessionIds: [sessionId], immediate: false })],
    { type: 'application/json' }
  );
  navigator.sendBeacon(`${BASE_URL}/closure-notify`, blob);
});
```

---

## ⚙️ Environment Variables

Create a `.env` file in your project root to configure the connection to the upstream private AI Agent server:

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `HOST_IAGENT` | No | `127.0.0.1` | Hostname or IP address of the private AI Agent service. |
| `PORT_IAGENT` | No | `4500` | Port where the private AI Agent service is listening. |

*(The controller forwards requests to `http://${HOST_IAGENT}:${PORT_IAGENT}/api/<endpoint>`).*

---

## 🚀 API Endpoints

### Agent Lifecycle & Messaging

#### 1. Initialize Agent Session
Creates a new agent session on the backend service.

* **Endpoint:** `POST /init-agent`
* **Content-Type:** `application/json`

##### Request Body
| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `mode` | `string` | No | `"NormalDB"` | Execution mode for the agent session. |
| `appName` | `string` | No | `"NotDefinedApp"` | Identifier of the client application initializing the session. |

##### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/init-agent \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "NormalDB",
    "appName": "SupportPortal"
  }'
```

##### Response (`200 OK`)
```json
{
  "success": true,
  "message": "Intelligence Agent successfully initialized",
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": 200
}
```

---

#### 2. Send Message
Forwards a prompt to the active agent session and returns the generated answer.

* **Endpoint:** `POST /send-message`
* **Content-Type:** `application/json`

##### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | Active session identifier. |
| `message` | `string` | **Yes** | User input or prompt text. |
| `type` | `string` | No | Message classification or interaction type. |
| `promptWrapper` | `string` | No | Optional template wrapper applied to the prompt. |
| `model` | `string` | No | Target model name to use for inference. |

##### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/send-message \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "message": "Summarize today\'s database metrics.",
    "type": "query"
  }'
```

##### Response (`200 OK`)
```json
{
  "success": true,
  "message": "Message sent successfully",
  "answer": "Here is the summary of today's database metrics...",
  "status": 200
}
```

---

#### 3. Create Custom Model
Creates a custom model configuration bound to an active session.

* **Endpoint:** `POST /create-custom-model`
* **Content-Type:** `application/json`

##### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | Active session identifier. |
| `modelName` | `string` | **Yes** | Name assigned to the custom model. |
| `from` | `string` | **Yes** | Base model identifier. |
| `system` | `string` | No | System prompt instructions. |
| `parameters` | `object` | No | Model inference hyperparameters (e.g., `temperature`, `top_p`). |

##### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/create-custom-model \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "modelName": "sql-analyst",
    "from": "llama3:8b",
    "system": "You are a senior PostgreSQL database analyst. Answer concisely with SQL queries.",
    "parameters": {
      "temperature": 0.2,
      "top_p": 0.9
    }
  }'
```

##### Response (`200 OK`)
```json
{
  "success": true,
  "message": "Model created successfully",
  "status": 200
}
```

---

#### 4. Fix / Update Model System
Updates the system prompt and parameters for an existing session model.

* **Endpoint:** `POST /fix-model-system`
* **Content-Type:** `application/json`

##### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Yes** | Active session identifier. |
| `system` | `string` | **Yes** | Updated system prompt text. |
| `parameters` | `object` | No | Updated model parameters. |

##### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/fix-model-system \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "system": "You are a strict read-only SQL assistant. Never generate INSERT, UPDATE, or DELETE statements.",
    "parameters": {
      "temperature": 0.1
    }
  }'
```

##### Response (`200 OK`)
```json
{
  "success": true,
  "message": "Model fixed successfully",
  "status": 200
}
```

---

### Session Expiration & Grace Period

#### 5. Consult Expired Session
Checks whether a session is still active. If the session is currently within the 10-second tab-closure grace period, it immediately reports `"active"` without hitting the upstream server.

* **Endpoint:** `POST /expired-session-consult`
* **Content-Type:** `application/json`

##### Request Body
```json
{
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

##### Response (`200 OK`)
```json
{
  "success": true,
  "msg": "Session is in grace period",
  "status": "active"
}
```

---

#### 6. Notify Session Closure
Schedules session termination after the **10-second grace period**, or closes sessions immediately when `immediate: true` is passed (e.g., manual session reset).

* **Endpoint:** `POST /closure-notify`
* **Content-Type:** `application/json`

##### Request Body
| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Yes** | - | Array of session IDs to close. |
| `immediate` | `boolean` | No | `false` | If `true`, bypasses the 10s grace period and closes immediately. |

##### Response
* **204 No Content**

---

#### 7. Cancel Scheduled Closure
Aborts pending closure timers when a user reloads the page or returns within the 10-second grace period. If no local timer exists, it verifies with the backend whether the session is still alive.

* **Endpoint:** `POST /closure-cancel`
* **Content-Type:** `application/json`

##### Request Body
```json
{
  "activeSessionIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
}
```

##### Response (`200 OK`)
```json
{
  "cancelledIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
}
```

---

### History Export

#### 8. Export Conversation History
Retrieves the formatted conversation history for a given session.

* **Endpoint:** `POST /export-history`
* **Content-Type:** `application/json`

##### Request Body
```json
{
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

##### Response (`200 OK`)
Returns the formatted history payload provided by the upstream agent backend.

---

### Error Responses
All endpoints *(except `/closure-cancel`)* normalize upstream or network errors into a standard HTTP `500` format:

```json
{
  "success": false,
  "error": "Error in the Agent API Controller Module: Failed to send the message",
  "details": "fetch failed"
}
```



=======================================================================================



# 🤖 Intelligence Agent REST API

API Gateway REST desarrollada en Node.js y Express diseñada para gestionar el ciclo de vida, la configuración dinámica de modelos, la mensajería y la expiración de sesiones de un servicio backend privado de Agente de IA.

Incluye un **mecanismo de período de gracia de 10 segundos** ante el cierre o recarga de pestañas del navegador, evitando la pérdida accidental de sesiones activas y garantizando la liberación automática de recursos en el servidor.

---

## ✨ Características Principales

* **Gestión del Ciclo de Vida de Sesiones:** Inicializa sesiones aisladas del agente de IA (`NormalDB` u otros modos) asociadas a cada aplicación cliente.
* **Personalización Dinámica de Modelos:** Permite crear modelos personalizados al vuelo (`create-custom-model`) y actualizar en caliente el *system prompt* y parámetros (`fix-model-system`).
* **Período de Gracia ante Cierre de Pestaña:** Utiliza un mapa de temporizadores en memoria (`pendingClosures`) para retrasar **10 segundos** la eliminación definitiva de la sesión cuando el usuario cierra o recarga la página, permitiendo recuperarla si vuelve a tiempo.
* **Exportación de Historial:** Obtiene el registro formateado de la conversación listo para su descarga desde el cliente.
* **Manejo Estandarizado de Errores:** Actúa como proxy seguro frente al servicio privado de IA y normaliza errores de red o del backend en respuestas JSON HTTP `500` estructuradas.

---

## 🏗️ Arquitectura y Flujo del Período de Gracia

Cuando un usuario recarga la página o cierra una pestaña del navegador, los eventos `beforeunload` / `pagehide` invocan `/closure-notify`. En lugar de destruir la sesión al instante, el gateway retiene el borrado durante **10 segundos**. Si la página vuelve a cargar dentro de ese intervalo, `/closure-cancel` detiene el temporizador y conserva la sesión intacta:

```mermaid
sequenceDiagram
    autonumber
    actor Navegador as Navegador Cliente
    participant API as Gateway Node.js Express
    participant Timers as pendingClosures (TTL 10s)
    participant Backend as Agente IA Privado (:4500)

    Note over Navegador, Backend: 1. Inicialización y Chat
    Navegador->>API: POST /init-agent { mode, appName }
    API->>Backend: Reenvía a /api/init-agent
    Backend-->>API: { sessionId }
    API-->>Navegador: 200 OK { sessionId }

    Navegador->>API: POST /send-message { sessionId, message }
    API->>Backend: Reenvía a /api/send-message
    Backend-->>API: { answer }
    API-->>Navegador: 200 OK { answer }

    Note over Navegador, Timers: 2. Recarga de Página / Cierre de Pestaña
    Navegador->>API: POST /closure-notify { activeSessionIds, immediate: false }
    API->>Timers: Inicia temporizador de 10s
    API-->>Navegador: 204 No Content

    alt El usuario recarga antes de 10 segundos
        Navegador->>API: POST /closure-cancel { activeSessionIds }
        API->>Timers: clearTimeout(sessionId)
        API-->>Navegador: 200 OK { cancelledIds: [sessionId] }
    else Pasan los 10 segundos (Pestaña cerrada)
        Timers->>API: Expira el temporizador
        API->>Backend: POST /api/closure-notify { activeSessionIds }
        Backend-->>API: Sesión eliminada permanentemente
    end
```

---

## 💻 Ejemplo de Integración en Cliente (JavaScript `fetch` y `sendBeacon`)

A continuación se muestra cómo inicializar o recuperar una sesión tras recargar la página, enviar mensajes y notificar el cierre de pestaña:

```javascript
const BASE_URL = 'http://localhost:3000';

// 1. Inicializar nueva sesión o recuperarla tras recargar la página
async function initOrRecoverSession() {
  const savedId = sessionStorage.getItem('agentSessionId');

  if (savedId) {
    const cancelRes = await fetch(`${BASE_URL}/closure-cancel`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ activeSessionIds: [savedId] })
    });
    const { cancelledIds } = await cancelRes.json();

    if (cancelledIds.includes(savedId)) {
      console.log('Sesión recuperada:', savedId);
      return savedId;
    }
  }

  const res = await fetch(`${BASE_URL}/init-agent`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ mode: 'NormalDB', appName: 'MiAppWeb' })
  });
  const data = await res.json();
  sessionStorage.setItem('agentSessionId', data.sessionId);
  return data.sessionId;
}

// 2. Enviar un mensaje al Agente de IA
async function askAgent(sessionId, message) {
  const res = await fetch(`${BASE_URL}/send-message`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ sessionId, message, type: 'chat' })
  });
  if (!res.ok) throw new Error((await res.json()).error);
  const { answer } = await res.json();
  return answer;
}

// 3. Notificar al gateway al cerrar o recargar la pestaña (gracia de 10s)
window.addEventListener('pagehide', () => {
  const sessionId = sessionStorage.getItem('agentSessionId');
  if (!sessionId) return;

  const blob = new Blob(
    [JSON.stringify({ activeSessionIds: [sessionId], immediate: false })],
    { type: 'application/json' }
  );
  navigator.sendBeacon(`${BASE_URL}/closure-notify`, blob);
});
```

---

## ⚙️ Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto para configurar la conexión con el servidor privado del Agente de IA:

| Variable | Obligatoria | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `HOST_IAGENT` | No | `127.0.0.1` | Hostname o dirección IP del servicio privado del Agente de IA. |
| `PORT_IAGENT` | No | `4500` | Puerto en el que escucha el servicio privado del Agente de IA. |

*(El controlador reenvía las peticiones a `http://${HOST_IAGENT}:${PORT_IAGENT}/api/<endpoint>`).*

---

## 🚀 Endpoints de la API

### Ciclo de Vida del Agente y Mensajería

#### 1. Inicializar Sesión del Agente
Crea una nueva sesión de agente en el servicio backend.

* **Endpoint:** `POST /init-agent`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
| Parámetro | Tipo | Obligatorio | Por defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `mode` | `string` | No | `"NormalDB"` | Modo de ejecución de la sesión del agente. |
| `appName` | `string` | No | `"NotDefinedApp"` | Identificador de la aplicación cliente que inicia la sesión. |

##### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/init-agent \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "NormalDB",
    "appName": "PortalSoporte"
  }'
```

##### Respuesta (`200 OK`)
```json
{
  "success": true,
  "message": "Intelligence Agent successfully initialized",
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": 200
}
```

---

#### 2. Enviar Mensaje
Reenvía un *prompt* a la sesión activa del agente y devuelve la respuesta generada.

* **Endpoint:** `POST /send-message`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
| Parámetro | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | Identificador de la sesión activa. |
| `message` | `string` | **Sí** | Texto o consulta del usuario. |
| `type` | `string` | No | Clasificación o tipo de interacción del mensaje. |
| `promptWrapper` | `string` | No | Plantilla envolvente opcional aplicada al *prompt*. |
| `model` | `string` | No | Nombre del modelo objetivo para la inferencia. |

##### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/send-message \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "message": "Resume las métricas de la base de datos de hoy.",
    "type": "query"
  }'
```

##### Respuesta (`200 OK`)
```json
{
  "success": true,
  "message": "Message sent successfully",
  "answer": "Aquí tienes el resumen de las métricas de hoy...",
  "status": 200
}
```

---

#### 3. Crear Modelo Personalizado
Crea una configuración de modelo personalizado vinculada a una sesión activa.

* **Endpoint:** `POST /create-custom-model`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
| Parámetro | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | Identificador de la sesión activa. |
| `modelName` | `string` | **Sí** | Nombre asignado al modelo personalizado. |
| `from` | `string` | **Sí** | Identificador del modelo base. |
| `system` | `string` | No | Instrucciones del *system prompt*. |
| `parameters` | `object` | No | Hiperparámetros de inferencia del modelo (ej. `temperature`, `top_p`). |

##### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/create-custom-model \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "modelName": "analista-sql",
    "from": "llama3:8b",
    "system": "Eres un analista senior de PostgreSQL. Responde de forma concisa con consultas SQL.",
    "parameters": {
      "temperature": 0.2,
      "top_p": 0.9
    }
  }'
```

##### Respuesta (`200 OK`)
```json
{
  "success": true,
  "message": "Model created successfully",
  "status": 200
}
```

---

#### 4. Actualizar Sistema del Modelo
Modifica el *system prompt* y los parámetros de un modelo existente en la sesión.

* **Endpoint:** `POST /fix-model-system`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
| Parámetro | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `sessionId` | `string` | **Sí** | Identificador de la sesión activa. |
| `system` | `string` | **Sí** | Nuevo texto para el *system prompt*. |
| `parameters` | `object` | No | Nuevos parámetros del modelo. |

##### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/fix-model-system \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "system": "Eres un asistente SQL estrictamente de solo lectura. Nunca generes sentencias INSERT, UPDATE ni DELETE.",
    "parameters": {
      "temperature": 0.1
    }
  }'
```

##### Respuesta (`200 OK`)
```json
{
  "success": true,
  "message": "Model fixed successfully",
  "status": 200
}
```

---

### Expiración de Sesión y Período de Gracia

#### 5. Consultar Expiración de Sesión
Comprueba si una sesión sigue activa. Si la sesión se encuentra dentro del período de gracia de 10 segundos tras cerrar una pestaña, responde `"active"` directamente sin consultar al backend.

* **Endpoint:** `POST /expired-session-consult`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
```json
{
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

##### Respuesta (`200 OK`)
```json
{
  "success": true,
  "msg": "Session is in grace period",
  "status": "active"
}
```

---

#### 6. Notificar Cierre de Sesión
Programa el cierre definitivo de las sesiones tras el **período de gracia de 10 segundos**, o las cierra de inmediato si se envía `immediate: true` (por ejemplo, al pulsar "Nueva sesión").

* **Endpoint:** `POST /closure-notify`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
| Parámetro | Tipo | Obligatorio | Por defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `activeSessionIds` | `string[]` | **Sí** | - | Lista de IDs de sesión a cerrar. |
| `immediate` | `boolean` | No | `false` | Si es `true`, omite los 10s de gracia y cierra la sesión al instante. |

##### Respuesta
* **204 No Content**

---

#### 7. Cancelar Cierre Programado
Cancela los temporizadores de cierre pendientes cuando el usuario recarga la página o regresa antes de que expiren los 10 segundos. Si no existe temporizador local, verifica con el backend si la sesión sigue viva.

* **Endpoint:** `POST /closure-cancel`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
```json
{
  "activeSessionIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
}
```

##### Respuesta (`200 OK`)
```json
{
  "cancelledIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
}
```

---

### Exportación de Historial

#### 8. Exportar Historial de Conversación
Obtiene el historial formateado de la conversación para una sesión determinada.

* **Endpoint:** `POST /export-history`
* **Content-Type:** `application/json`

##### Cuerpo de la Petición (JSON)
```json
{
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

##### Respuesta (`200 OK`)
Devuelve el objeto con el historial formateado proporcionado por el backend del agente.

---

### Respuestas de Error
Todos los endpoints *(excepto `/closure-cancel`)* normalizan los fallos de red o del servidor privado en un formato JSON HTTP `500` estándar:

```json
{
  "success": false,
  "error": "Error in the Agent API Controller Module: Failed to send the message",
  "details": "fetch failed"
}
```
