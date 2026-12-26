# 🤖 ROBERTO 2.0: Asistente WhatsApp con Arquitectura Agentic en n8n

> **Documentación Técnica de Implementación, Infraestructura y Operación**  
> *Fecha de actualización:* Diciembre 2026  
> *Autor / Arquitecto:* Equipo Carmay Dev & El Gentleman Orchestrator  
> *Entorno:* VPS `carmay-dev` | n8n (`https://carmayn8n.cloud`) | Baileys WhatsApp REST API  

---

## 📌 1. Resumen Ejecutivo y Metas Cumplidas

El asistente anterior de WhatsApp (**Roberto 1.0**) operaba mediante scripts monolíticos lineales con parsing rígido por expresiones regulares y SSH directo, lo que causaba fallos ante variaciones en el lenguaje, bloqueos al consultar hojas de cálculo y falta de control de accesos.

**ROBERTO 2.0** transforma el sistema en una **red de agentes de inteligencia artificial (Agentic System)** montada sobre **n8n**, gobernada por modelos LLM (`auto` vía FreeLLM Router), con herramientas desacopladas, control de acceso de confianza cero (*Zero-Trust*), gestión personal de tareas persistentes en Markdown y un motor recursivo de compactación automática de memoria post-ejecución.

---

## 🏗️ 2. Topología y Mapa de Infraestructura

```
                            [ Cliente WhatsApp ]
                                     │
                                     ▼
                     [ Baileys WhatsApp API (:3000) ]
                                     │ (POST webhook)
                                     ▼
                [ n8n: Webhook roberto-whatsapp-webhook ]
                                     │
                     [ 1. Filtro de Seguridad y Roles ] ──(No autorizado)──▶ [ Descarte silencioso ]
                      (x-api-key via $env + Whitelist 7)
                                     │
                        [ 2. Filtro Anti-Ruido ]
                                     │
                      [ 3. Rate Limit PostgreSQL ($1) ]
                         /                       \
                        / (Álvaro - Admin)        \ (6 Empleados)
                       ▼                           ▼
            [ Agente IA (Admin) ]       [ Agente IA (Empleado) ]
             ├─ Memoria PostgreSQL       ├─ Memoria PostgreSQL
             ├─ buscar_inventario        ├─ buscar_inventario
             ├─ buscar_ventas_diarias    ├─ buscar_ventas_diarias
             ├─ gestionar_tareas         ├─ gestionar_tareas
             └─ mcp_filesystem (Host)           │
                       \                       /
                        \                     /
                         ▼                   ▼
                     [ Formateador WhatsApp & Splitter ]
                      (Si salida vacía → descarte silencioso)
                                     │
                     [ Enviar Mensaje a Baileys (:3000) ]
                      (Credencial Baileys WhatsApp API Key)
                                     │
                     [ Preparar Compactación (1 ítem) ]
                                     │ (Asíncrono)
                                     ▼
                [ Subflujo: Compactador de Memoria de Sesión ]
                                     │
                 (Valida sessionId -> FreeLLM -> PostgreSQL)

  * Cualquier fallo en ROBERTO o sus subflujos dispara `errorWorkflow: lSGGahgwCN6ttEj4`,
    notificando únicamente a Álvaro por WhatsApp sin enviar errores al usuario.
```

---

## ⚙️ 3. Servicios Locales y Puertos Clave

| Servicio | Puerto Local | Contenedor / Proceso | Función |
| :--- | :---: | :--- | :--- |
| **Baileys WhatsApp API** | `3000` | Docker `baileys-sales-api` | Recepción y envío de WhatsApp (`/send`) |
| **n8n Automation** | `5678` | Docker `n8n-app` | Orquestador de agentes y webhooks |
| **PostgreSQL n8n** | `5432` | Docker `n8n-postgres` | Memoria conversacional (`historial_chat_bot`) |
| **FreeLLM Relay** | `3006` -> `3005` | systemd `freellmapi-relay` | Puente de red Docker hacia FreeLLM Router |
| **MCP Filesystem Bridge** | `3008` | systemd `mcp-filesystem` | Ejecución bash y acceso a archivos del host |
| **OpenCode Web** | `4096` | systemd `opencode-server` | IDE de desarrollo web |
| **OmniRoute Proxy** | `20128` | Proceso `omniroute` | Proxy de modelos LLM |

---

## 🔐 4. Control de Acceso y Modelo de Confianza Cero (Zero-Trust)

El nodo `Filtro de Seguridad y Roles` en n8n evalúa el remitente (`chatId`) antes de permitir el paso al agente:

| Usuario | Teléfono / JID | Rol | Permisos | Slug / Archivo de Tareas |
| :--- | :--- | :---: | :--- | :--- |
| **Álvaro** | `5359253999@s.whatsapp.net` | **Admin** | Acceso Total: Inventario, Ventas, Tareas, Shell Bash y Archivos VPS (`mcp_filesystem`). | `alvaro` (`alvaro_tareas.md`) |
| **Betty** | `5352889482@s.whatsapp.net` | **Admin** | Acceso Total: Inventario, Ventas, Tareas, Registro de Trabajo, Búsqueda Web, Shell Bash y Archivos VPS (`mcp_filesystem`). | `betty` (`betty_tareas.md`) |
| **Alejandro** | `5355589662@s.whatsapp.net` (y `@lid`) | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas (propias o asignación con aviso). Bloqueo total a terminal o archivos del sistema. | `alejandro` (`alejandro_tareas.md`) |
| **Ilianis** | `5363791924@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `ilianis` (`ilianis_tareas.md`) |
| **Danay** | `5353386790@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `danay` (`danay_tareas.md`) |
| **Daniela** | `5358361408@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `daniela` (`daniela_tareas.md`) |
| **Meyvis** | `5359069266@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `meyvis` (`meyvis_tareas.md`) |
| **Carlos** | `17866307442@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `carlos` (`carlos_tareas.md`) |
| **Rioger** | `5356644677@s.whatsapp.net` | **Empleado** | Acceso Estricto: Inventario, Ventas, Búsqueda Web y Tareas. Bloqueo total a terminal o archivos del sistema. | `rioger` (`rioger_tareas.md`) |

Cualquier número fuera de esta lista blanca o sin `x-api-key` válida (`$env.BAILEYS_API_KEY`) es descartado en el primer nodo tras el webhook sin ejecutar consultas ni activar el LLM.

### Manejo de Errores y Secretos
- **Errores silenciosos para el usuario:** Ningún error técnico o vacío se reenvía al usuario final (`Formateador WhatsApp` descarta salidas vacías). Todos los workflows de ROBERTO enlazan `errorWorkflow: lSGGahgwCN6ttEj4` (`Alerta de Errores - Reactivación WhatsApp`), que notifica exclusivamente a Álvaro por WhatsApp.
- **Secretos fuera de Git:** Los workflows utilizan `$env.BAILEYS_API_KEY`, `$env.FREELLM_API_KEY` y la credencial de n8n `Baileys WhatsApp API Key`.

---

## 🛠️ 5. Catálogo de Workflows y Herramientas

### 5.1. Workflow Maestro: `ROBERTO 2.0: WhatsApp AI Agent` (`duTyEtAIH4WSvKyJ`)
- **Webhook:** `https://carmayn8n.cloud/webhook/roberto-whatsapp-webhook`
- **Filtro Anti-Ruido:** Descarta estados (`status@broadcast`) y mensajes multimedia sin texto (imágenes o audios vacíos) para evitar caídas en LangChain.
- **Formateador WhatsApp:** Sanitiza caracteres markdown no soportados por WhatsApp y divide respuestas largas si exceden los límites.

### 5.2. Herramienta Inventario Carmay (`IC4wXZ3a5FqkrBAh`)
- **Conexión:** Google Sheets (Lectura Estricta / *Read-Only*).
- **Protección implementada:** No permite consultas vacías que vuelquen la base de datos completa. Requiere término específico o `return_all: true` / `__todo__`.
- **Valores monetarios:** Siempre en CUP.

### 5.3. Herramienta Ventas Diarias (`FaaxAYHHfhkB6veq`)
- **Conexión:** Google Sheets (Lectura Estricta, Cuenta OAuth2 renovada).
- **Corrección de Bug:** Se eliminó la condición errónea `if (rowNum < 6) continue;` que descartaba ventas.
- **Estructuración:** Devuelve 3 canales contables separados:
  1. *Ventas Tienda* (físicas).
  2. *Ventas Gestores / Mensajería*.
  3. *Facturación y Catálogo*.

### 5.4. Herramienta Gestión de Tareas (`SbFjIZ4AVJ3xqMCa`)
- **Persistencia:** Archivos locales en `/home/carmay-dev/usuarios/<slug>_tareas.md` y archivo histórico de completadas en `<slug>_tareas_completadas.md` (con lista blanca estricta; sin fallback al administrador).
- **Asignación cruzada y privacidad:** Cualquier usuario puede asignar tareas a otro (`- [ ] (<Requester>) <tarea> *(Agregado: YYYY-MM-DD)*`), disparando una notificación automática por WhatsApp al destinatario. Consultar/completar/eliminar tareas de otro usuario está restringido al propietario o a `admin`.

### 5.5. Herramienta MCP Filesystem Bridge (`VcItYRWhWTmYxCeE`)
- **Servicio:** `http://localhost:3008` (systemd `mcp-filesystem`, timeouts ampliados a `300s` / `310s` en n8n).
- **Capacidades para Admin:**
  - `execute_command`: Ejecuta comandos bash en el host (`/home/carmay-dev`).
  - `read_file`, `write_file`, `list_directory`, `search_files`.

### 5.6. Herramienta Registro de Trabajo Admin (`9walSTm7HQZNFTBw`)
- **Persistencia:** `/home/carmay-dev/usuarios/<admin>_registro_trabajo.md` (Álvaro y Betty).
- **Recordatorio 6 PM (`TZzuPd32T5co23wa`):** Envía aviso diario a las `18:00` (`America/Havana`) por WhatsApp a Álvaro.

### 5.7. Herramienta Búsqueda Web Tavily (`FwWvp5Uj3gv3F9UV`)
- **Conexión:** API `https://api.tavily.com/search` con credencial `Tavily Search API Key` (`httpBearerAuth`). Disponible para Admin y Empleados.

### 5.8. Recordatorio Matutino 7 AM (`5vCmuTze3iuBGBI9`)
- **Función:** Trigger horario diario a las `07:00` (`America/Havana`) que dispara el webhook de `ROBERTO 2.0` (`duTyEtAIH4WSvKyJ`) para enviar por WhatsApp a Álvaro sus tareas pendientes reales (Telegram deprecado).

---

## 🧠 6. Motor Recursivo de Compactación de Memoria (`j9TYtDc6VR6ixnnG`)

### El Problema Resuelto:
Si un agente acumula cientos de turnos en PostgreSQL, la ventana de contexto del LLM se satura, las respuestas se vuelven lentas y costosas, y el agente pierde la atención operativa.

### La Solución Implementada:
1. **Asincronía Real:** Se ejecuta tras enviar el mensaje a WhatsApp. El usuario no sufre latencia.
2. **Auditoría Post-Turno:** Mide el volumen en caracteres (`length(message::text)`) y el conteo de mensajes de la sesión.
3. **Reserva Reciente:** Mantiene intactos los últimos **6 turnos** para preservar la fluidez inmediata de la conversación.
4. **Compresión Semántica:** Envía el historial antiguo a FreeLLM (`auto`) con un prompt especializado que extrae:
   - Hechos del usuario y preferencias.
   - Estado de tareas y acuerdos.
   - Fechas, ventas y productos mencionados.
5. **Consolidación en PostgreSQL:** Guarda el bloque `[MEMORIA RESUMIDA DE CONVERSACIONES ANTERIORES]` como mensaje en la base de datos y borra las filas antiguas procesadas (`DELETE WHERE id IN (...)`).

---

## 💬 7. Prompts Maestros Inyectados

### 👑 Administrador (Álvaro)
- **Tono:** Ejecutivo, leal, eficiente, con fino humor inteligente y absoluto rigor técnico.
- **Trato:** Siempre llamado por su nombre (**Álvaro**).
- **Conocimiento del VPS:** Incluye mapa de puertos, microservicios y referencia directa a `/home/carmay-dev/proyectos/CONVENCIONES_VPS.md` (leíble mediante `read_file`).
- **Regla de Ventas:** Obligación estricta de consultar `buscar_ventas_diarias` en vivo; jamás responder ventas desde la memoria.

### 👥 Empleados (Betty / Alejandro)
- **Tono:** Cordial, atento, servicial y amigable para el trabajo en equipo.
- **Trato:** Siempre llamados por su nombre de pila (**Betty**, **Alejandro**).
- **Límites de Seguridad:** Sin acceso a comandos de terminal ni archivos del sistema; asistencia centrada en inventario, ventas y sus recordatorios de tareas.

---

## 📁 8. Archivos Versionados en el Repositorio

- `workflow_duTyEtAIH4WSvKyJ_roberto_2_whatsapp.json`: Flujo maestro del agente.
- `workflow_SbFjIZ4AVJ3xqMCa_gestionar_tareas.json`: Subflujo de tareas personales y asignación cruzada.
- `workflow_j9TYtDc6VR6ixnnG_compactador_memoria.json`: Subflujo de compactación de contexto.
- `workflow_VcItYRWhWTmYxCeE_mcp_filesystem.json`: Subflujo bridge MCP Filesystem Host.
- `workflow_9walSTm7HQZNFTBw_registro_trabajo.json`: Subflujo de registro de trabajo (Admin).
- `workflow_FwWvp5Uj3gv3F9UV_buscar_web.json`: Subflujo de búsqueda web con Tavily.
- `workflow_TZzuPd32T5co23wa_recordatorio_registro_trabajo.json`: Recordatorio diario 6 PM (WhatsApp).
- `workflow_5vCmuTze3iuBGBI9_briefing_diario.json`: Recordatorio matutino 7 AM vía `ROBERTO 2.0` (WhatsApp).
- `/home/carmay-dev/scripts/mcp-filesystem/server.js`: Servidor bridge MCP host.
- `/home/carmay-dev/scripts/freellmapi-relay.js`: Relay Docker de FreeLLM.
- `/home/carmay-dev/usuarios/*.md`: Archivos de tareas por usuario.
- `CONVENCIONES_VPS.md`: Guía maestra de infraestructura del servidor.

---

## 📌 9. Pendientes y Mejoras Futuras

- [x] **Formato WhatsApp (Tablas Markdown):** `Formateador WhatsApp` en `duTyEtAIH4WSvKyJ` convertido a tablas monoespaciadas (` ```...``` `) antes de dividir en chunks de 4000 caracteres.
- [x] **Agrupación de mensajes (5 s) + bloqueo mientras responde:** *Debounce* de 5 s en `whatsappAPI/src/whatsapp.ts` (`join(' ')`) + candado en tiempo de ejecución por `chatId` en `duTyEtAIH4WSvKyJ` (`Rate Limit PostgreSQL` + `Liberar Lock Usuario`).
- [x] **Límite de operaciones del Agente IA + timeouts:** `maxIterations: 200` en `Agente IA (Admin)` / `Agente IA (Empleado)` (sin timer de corte) y timeouts ampliados en `server.js` (300 s) y `VcItYRWhWTmYxCeE` (310 s).
- [x] **Fix del Compactador de Memoria (`j9TYtDc6VR6ixnnG`):** Reemplazado `$env.FREELLM_API_KEY` por la credencial `FreeLLM ROBERTO (reserva)`.
- [ ] **Acceso a Google Calendar para Álvaro:** Evaluar e implementar herramienta de calendario exclusiva para el rol Admin.
- [x] **Respaldo local:** Exportado y versionado `Roberto: Briefing Diario` (`5vCmuTze3iuBGBI9`) y workflows actualizados en el repositorio.
