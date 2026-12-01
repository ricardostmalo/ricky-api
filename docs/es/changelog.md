# Cambios

URL: https://getricky.ai/docs/api/changelog

> Versiones y cambios de la API de Ricky.

Esta página registra los cambios de la API. Un cambio incompatible solo llega en una versión nueva de la ruta y se anuncia aquí.

## 29 de noviembre de 2026

**Asigna el chat a quien envió el mensaje.** Cambio compatible con la v1. En un workflow de formato 2 con el disparador `outbound_message_sent`, el paso `assign_user` acepta `"target": "message_sender"` en lugar de `user_id` y `user_ids`: asigna la conversación a la persona que mandó el mensaje que arrancó el flujo. El paso registra `no_person_sender` si ese mensaje no lo mandó una persona, y `assignee_changed` —sin reasignar nada— si la conversación ya cambió de responsable desde ese envío. En el historial, una visita de `assign_user` puede traer esos dos estados. Consulta [Workflows](./workflows.md#los-pasos).

## 28 de noviembre de 2026

**Subir el encabezado de un paso de plantilla.** `POST /workflow-header-files` descarga un archivo de `url` (imagen JPEG o PNG hasta 5 MB, video MP4 o 3GP hasta 16 MB, documento PDF u Office hasta 100 MB, con los primeros bytes de ese tipo) y responde `attachment_id`, `file_name`, `mime_type` y `size` para el `header_media` de un paso `send_whatsapp_template`, en un borrador, `POST /workflows` o `PATCH /workflows/{workflow_id}`. El tipo y el tamaño de `header_media` son siempre los que Ricky guardó: un borrador cuyo `header_media` dice otros ahora recibe `400 invalid_input`, como ya pasaba en las rutas completas. Consulta [Workflows](./workflows.md).

**`on_failure` en toda acción y la ventana en todo `send_message`.** Toda acción que puede fallar (todas menos `decision`, `wait`, `end` y las respuestas de llamada) acepta y devuelve `on_failure` opcional: el id del paso que sigue cuando la acción no se puede completar (el agente, la persona, la etiqueta o el campo ya no existen, o el fallo sigue tras los reintentos), o `null` para que la ejecución termine fallida con el motivo `step_failed`. Todo `send_message`, tenga o no `on_failure`, revisa la ventana de respuesta del canal antes de enviar y espera a que el canal acepte el mensaje antes de seguir por `next`; sin `on_failure`, un mensaje que no llega termina la ejecución fallida en vez de seguir. En el historial, una visita puede traer el estado `step_failed` con `resume: "failed"`. Es un cambio compatible en la forma (los campos son opcionales) y cambia el comportamiento de `send_message` sin `on_failure`.

**Pasos de plantilla en las rutas completas.** `POST /workflows` y `PATCH /workflows/{workflow_id}` crean y reemplazan un paso `send_whatsapp_template`. Sus `parameters` toman `customer_first_name` o `{ "text": … }`. Conserva la imagen de encabezado guardada de un paso con `has_header_image: true`, o nombra otro archivo de workflows de la organización con `header_media` (`attachment_id`, `file_name`, `mime_type`, `size`); una solicitud nunca envía una ruta de almacenamiento. Consulta [Workflows](./workflows.md).

**El `source` de un workflow programado es un solo objeto.** El `source` de un workflow programado se describe ahora como un solo objeto: `kind`, la fuente conectada, y sus ajustes (`days_ahead`, `appointment_states`, `requested_by`), cada uno presente cuando la fuente lo tiene. El JSON que viaja no cambia. Los SDK generados unen las cuatro variantes de `source` en un solo tipo, así que el código que importa una clase de variante (por ejemplo `WorkflowDefinition1Source1` en Python) o distingue por `kind` para leer `days_ahead` debe usar el tipo único.

**`createWorkflow` puede responder `422 rule_violation`.** En una organización que escribe workflows de formato 2, una creación que el motor de workflows no puede ejecutar se rechaza con `422 rule_violation` y no se guarda nada.

**Un `draft` reemplazado sigue `draft`.** `PATCH /workflows/{workflow_id}` conserva el estado de un workflow `draft`; antes, reemplazar la definición de algunos workflows `draft` los dejaba `paused`. Ningún estado ejecuta nada.

**`on_failure` en `send_message`.** Un paso `send_message` acepta y devuelve `on_failure`, la salida «Si falla». Con `on_failure` (el id de un paso, o `null`), el paso revisa que el contacto haya escrito dentro de la ventana de respuesta del canal (24 horas en WhatsApp) antes de enviar, espera a que el canal acepte el mensaje y sigue por `next`. Si la ventana está cerrada, el canal lo rechaza o no confirma en una hora, sigue por `on_failure`; con `null`, la ejecución termina fallida con el motivo `outside_service_window`, `delivery_failed` o `delivery_timeout`. Sin el campo, el paso envía y sigue de inmediato, como antes. En el historial, una visita puede traer `resume: "failed"` y los estados `outside_service_window` y `sent`. Es un cambio compatible: el campo es opcional.

## 27 de noviembre de 2026

Al crear o reemplazar un workflow de conversación completo por REST, el asistente o MCP, se comprueban las mismas reglas del grafo que al guardar un borrador. Cada paso necesita un id único no vacío y un tipo admitido. Conecta todos los pasos desde la entrada por salidas que el paso pueda tomar. Todos los destinos deben existir, cada condición debe tener un tipo y cada comparación debe indicar su campo. La primera infracción devuelve `invalid_input` con su ruta. Un reemplazo rechazado conserva la definición vigente. Un paso `branch`, obsoleto, se comprueba como la `decision` en la que se convierte.

## 26 de noviembre de 2026

El campo `name` de una rama de `decision` es opcional. El editor numera las ramas sin nombre en el orden en que se revisan. Al publicar se reservan los nombres de la salida de respaldo «Si no», «Otherwise», «If none match» y «Si ninguna coincide». Se ignoran las mayúsculas y los espacios al principio y al final.

## 24 de noviembre de 2026

**Condiciones, `schedule` y `decision`.** Un workflow de conversación tiene una sola `condition` que decide si cada ocurrencia del disparador lo ejecuta: una comparación (`kind: "compare"`, con `field`, `operator` y su valor en `values`, `value`, `business_hours` o `name`) o un grupo `all` o `any` de condiciones, hasta tres niveles. El canal (`channel`), el horario (`time`), quién tiene la conversación (`assignee`: `person` con `user_id`, `agent` con `agent_id`, o `nobody`), su estado (`conversation_status`), la IA (`ai`), el primer mensaje (`message_first`), el tipo de mensaje (`message_type`), su texto (`message_text`) y su remitente (`message_sender`) son comparaciones. Sin una comparación `channel`, el workflow corre en todos los canales, también en los que se conecten después. El disparador `schedule` reemplaza a `at_time`: corre a una o más horas (`schedule.times`, cada una con `time` y `weekdays`) en la zona `schedule.timezone`, y su `condition` necesita una comparación `assignee` `is`. El paso `decision` reemplaza a `branch`: revisa en orden de 1 a 10 ramas (`branches`, cada una con `id`, `name`, `condition` y `next`), sigue por la primera cuya condición se cumple y, si ninguna se cumple, por su `next`. Una rama también puede comparar una respuesta guardada con `variable`. Consulta [Workflows](./workflows.md#condiciones).

**Campos que las respuestas ya no traen.** Es un cambio incompatible dentro de la v1, hecho así porque ninguna integración llamó las operaciones de workflows desde el 10 de noviembre de 2026. Las respuestas ya no incluyen `channel_ids`, `message_filters`, `sent_message_filters`, `at_time`, `conversation_filters`, la `condition` de horario (`inside_business_hours` y `outside_business_hours`) ni pasos `branch`. Una integración que los lea debe leer `condition`, `schedule` y los pasos `decision`. Las solicitudes los siguen aceptando, obsoletos, igual que el disparador `at_time`, y Ricky los guarda como la `condition`, el `schedule` y el `decision` equivalentes. Consulta [Campos obsoletos](./workflows.md#campos-obsoletos).

## 23 de noviembre de 2026 (noche)

**«A una hora» y «Cuando se le asigna un chat a alguien» reemplazan a `assigned_to`.** El disparador `assigned_to` y su campo `assigned_user_ids` se quitan: ningún workflow los usaba. Dos disparadores nuevos prenden o apagan la IA en conversaciones que siguen asignadas a su miembro, con los pasos `turn_on_ai` (con `agent_id`) y `turn_off_ai`, que solo ellos admiten. `at_time` se ejecuta una vez al día a la hora `at_time.time` (cuartos de hora), en los días de `at_time.weekdays` y la zona `at_time.timezone`, en cada conversación asignada en ese momento a alguien de `conversation_filters.assigned_user_ids`; no tiene `condition`. `conversation_assigned` se ejecuta cuando una conversación se asigna a un miembro (cualquiera, o alguien de `conversation_filters.assigned_user_ids`) mientras se cumple su `condition`; la asignación que hace un handoff de la IA no lo ejecuta. `conversation_filters.only_open` limita ambos a las conversaciones abiertas. Al prenderse la IA, si el contacto escribió de último en las últimas 23 horas, el agente contesta de una vez.

## 23 de noviembre de 2026 (tarde)

**«Chat asignado a» reemplaza a `team_away`.** El disparador `team_away` y su campo `coverage` se quitan: ningún workflow los usaba. El disparador `assigned_to` toma `assigned_user_ids` (los miembros cuyas conversaciones alcanza), un `condition` de horario obligatorio y un solo paso `turn_on_ai` con `agent_id`. Mientras una conversación está asignada a uno de esos miembros y se cumple el horario, ese agente la contesta sin cambiar la asignación; cuando empieza a cumplirse el horario, contesta las que ya esperaban respuesta y cuyo cliente escribió en las últimas 23 horas.

## 23 de noviembre de 2026

**Cobertura semanal y por persona.** Cambio compatible con la v1. `coverage` de un workflow `team_away` acepta `team_hours` en lugar de `starts_at` y `ends_at`: el agente cubre cada semana fuera de ese horario, y cada cierre empieza un periodo. `assigned_user_ids` limita la cobertura a las conversaciones asignadas a esos miembros. Al empezar cada periodo, el agente contesta las conversaciones que ya esperaban respuesta y cuyo cliente escribió en las últimas 23 horas.

## 16 de noviembre de 2026

**Al enviar un mensaje.** Cambio compatible con la v1. El disparador `message_sent` inicia un flujo cuando sale un mensaje que cumple `sent_message_filters`: `senders` (quién lo envió: `person`, `ai`, `automation`, `broadcast` o `external_app`) y, opcional, `text_contains`, comparado sin mayúsculas, tildes ni espacios repetidos. Corre en la siguiente revisión de vencimientos, cada 15 minutos, salvo que el contacto haya respondido antes. No admite `condition`.

## 15 de noviembre de 2026

**Cierre por falta de respuesta.** Los workflows aceptan `team_message_unanswered` con `inactivity_seconds` y un flujo de conversación. El disparador inicia el flujo; cerrar requiere un paso explícito `close_conversation`. El plazo empieza con cada nuevo mensaje del equipo; una respuesta del cliente cancela el cierre. Se ejecuta en la siguiente revisión de vencimientos, cada 15 minutos. Los workflows programados muestran `close_after_send`: cierra solo si el propio envío abrió el chat y no llegó otro mensaje después; esta opción se configura en el editor de Ricky.

**Conversación sin actividad.** El disparador `conversation_inactive` inicia un flujo después de `inactivity_seconds` sin mensajes ni reacciones de ninguna de las partes. Cada mensaje o reacción reinicia el plazo, aunque el último mensaje sea del cliente. Cerrar sigue siendo un paso separado `close_conversation`.

## 13 de noviembre de 2026

**Conversaciones que esperan respuesta.** Cambio compatible con la v1. `GET /conversations?awaiting_reply=true` lista las conversaciones que esperan respuesta del equipo: abiertas y con el último mensaje del contacto, sin contar reacciones. Son las mismas que `GET /reports/dashboard` cuenta en `awaiting_reply`. `last_message_from=customer` sigue igual. Consulta [Inbox](./inbox.md).

## 12 de noviembre de 2026

**Tendencias y comparación de Google Ads.** `/ads/google/campaigns` añade series diarias, periodo anterior de igual duración, totales y cambios relativos, costos por clic/conversión y tipo de campaña. Los denominadores cero y las consultas fallidas quedan como null. El reporte de anuncios y los conectores usan los mismos datos.

**Corrección del reporte de Google Ads.** `/ads/google/campaigns` devuelve métricas de campañas según Google Ads. Se retiró el mecanismo de códigos en mensajes de WhatsApp y sus campos `conversation_code`, `conversation_count` y `recent_conversation_ids`. Las conversiones que reporta Google siguen disponibles en `conversions`.

## 11 de noviembre de 2026

**Atribución de anuncios.** Cambio compatible con la v1. Las conversaciones responden `first_ad_referral` y `latest_ad_referral`, los mensajes `ad_referral`, y los contactos `first_ad_referral` y `last_ad_referral`: el anuncio de Meta del que vino el cliente, con el ID del anuncio y lo que Meta envió con él, y el nombre, la campaña y el conjunto del anuncio según la sincronización de Meta Ads de Ricky en `resolved`. `GET /conversations` y `GET /contacts` filtran por `ad_id`, `campaign_id`, `ad_set_id`, `referred_after` y `referred_before`; `GET /conversations` también por `last_activity_after` y `last_activity_before`. `GET /ads/conversations` lista cada conversación que trajo un anuncio en un período, con lo que pasó después, con `conversations:read`. El webhook `message.received` trae `ad_id` cuando el mensaje vino de un anuncio. Consulta [Atribución de anuncios](./ad-attribution.md).

## 8 de noviembre de 2026

**Quién contesta una llamada.** Cambio compatible con la v1. Un workflow de conversación acepta el `trigger` `call_received` y los pasos `answer_call` (`agent_id`) y `decline_call` (`text`): decide si un agente IA contesta una llamada de WhatsApp o si Ricky la rechaza y le escribe a quien llamó. Consulta [Workflows](./workflows.md#los-pasos).

**Horario por día.** Cambio compatible con la v1. El `business_hours` de un workflow recibe las franjas de cada día en `days` y los feriados en `closed_dates`, y un paso `branch` puede evaluar el horario con `business_hours` en lugar de una respuesta. `start`, `end` y `weekdays` se siguen aceptando y respondiendo, obsoletos. Consulta [Workflows](./workflows.md#horario-de-atención).

## 4 de noviembre de 2026

**Fotos de las ubicaciones.** Cambio compatible con la v1. Una ubicación puede tener una foto opcional: `POST /knowledge/locations/{location_id}/photo`, envía los bytes con `PUT` a la `upload_url` y luego `POST /knowledge/locations/{location_id}/photo/complete`; `DELETE /knowledge/locations/{location_id}/photo` la quita. Las ubicaciones responden `photo`, `null` cuando no tienen. Consulta [Agentes y conocimiento](./agents-and-knowledge.md#foto-de-una-ubicación).

## 3 de noviembre de 2026

**La IA responde hasta que alguien tome el traspaso.** Cambio compatible con la v1. Mientras `active_handoff` siga abierto, el agente de IA sigue respondiendo aunque `assigned_user_id` ya sea el miembro. El traspaso también se cierra cuando un miembro le escribe al cliente o se asigna la conversación a sí mismo, y el webhook `conversation.handoff_resolved` llega en esos casos.

## 2 de noviembre de 2026

**Texto completo de los archivos de conocimiento.** `GET /knowledge/files/{file_id}/reading` responde todo lo que Ricky leyó de un archivo `ready`, página por página si es un PDF, en Markdown: el texto que consultan los agentes. Los archivos ya no responden `preview`, el primer pedazo de ese texto; ninguna integración lo leía. Consulta [Agentes y conocimiento](./agents-and-knowledge.md#5-sube-un-archivo).

**Sin responsable del contacto.** Cambio compatible con la v1. Los contactos ya no tienen responsable: el miembro responsable es el de cada conversación (`assigned_user_id`). `owner_user_id` de los contactos queda obsoleto y siempre responde `null`; enviarlo al crear o editar un contacto se acepta y se ignora. El filtro `owner_user_id` de `GET /contacts` queda obsoleto y no devuelve contactos. `sync_contact_owner` al asignar una conversación queda obsoleto y se ignora; asignar una o varias conversaciones ya no cambia nada del contacto.

## 31 de octubre de 2026

**Sin etapas en los contactos.** Los contactos ya no responden `lifecycle_stage`, `GET /contacts` ya no filtra por `lifecycle_stage` y la audiencia `filter` de un envío ya no lo acepta ni lo responde; enviarlo al crear o editar un contacto o un envío recibe `400 invalid_input`. Ningún cliente usaba las etapas. `GET /contacts` ahora ordena por nombre, de la A a la Z.

**Meta Ads, en vivo.** Cambio compatible con la v1. `GET /ads/campaigns`, `GET /ads/ad-sets`, `GET /ads/ads` y `GET /ads/insights` leen en vivo de Meta las cuentas publicitarias conectadas de la organización, solo lectura, con el permiso `reports:read`. Consulta [Reportes](./reports.md#meta-ads-en-vivo).

## 26 de octubre de 2026

**Reporte de anuncios.** Cambio compatible con la v1. El período anterior (`previous`) de `GET /reports/ads` también responde `impressions` y `clicks`, para compararlos con el período como el gasto y las conversaciones.

## 23 de octubre de 2026

**Chat web.** Cambio compatible con la v1. Los canales, conversaciones, identidades de contactos y reportes pueden traer el tipo de canal `webchat`: el chat que una empresa pone en su sitio web. Los filtros por canal también aceptan `webchat`. Si tu integración trata los tipos de canal como una lista cerrada, agrega este valor.

**Sin modelo en los agentes.** Ricky elige el modelo de cada agente. Los agentes ya no responden `model`, `GET /agent-options` ya no responde `models` ni `default_model`, y crear o editar un agente con `model` recibe `400 invalid_input`. Ninguna integración usaba estos campos.

## 19 de octubre de 2026

**Estados de cita.** Cambio compatible con la v1. `GET /workflows/{workflow_id}/reminders/state-options` lista los estados de cita de Odoo que puede recordar un workflow de recordatorios. Consulta [Workflows](./workflows.md#estados-de-cita).

**Encabezados multimedia, asignación de variables y ajustes de números de WhatsApp.** Cambios compatibles con la v1.

* **Encabezados multimedia.** Las plantillas aceptan encabezados `IMAGE`, `VIDEO` y `DOCUMENT`. `POST /templates/media` y `POST /templates/media/complete` suben la muestra que revisa Meta y responden su `handle`. Una edición que mantiene un encabezado multimedia lo envía otra vez con un `handle` nuevo. Consulta [Plantillas y números de WhatsApp](./whatsapp.md#encabezados-de-imagen-video-y-documento).
* **Variables con campos del contacto.** `GET` y `PUT /templates/{template_id}/field-mappings` leen y reemplazan los campos del contacto que llenan las variables de una plantilla.
* **Gestión de números.** `PATCH /whatsapp-numbers/{channel_id}` activa o desactiva las llamadas. `PATCH /whatsapp-numbers/{channel_id}/business-profile` edita el perfil de empresa, `/profile-photo` pone la foto de perfil en tres pasos, `/display-name` pide a Meta revisar un nombre visible nuevo y `/refresh` lee el número en Meta. Requieren `conversations:write`.
* **Más datos de cada número.** Los números de WhatsApp también responden `name_status` y `business_profile`.

**Inbox.** Cambios compatibles con la v1.

* **Filtros del inbox.** `GET /conversations` acepta `channel_id`, `tag_id`, `unread`, `pending_handoff`, `last_message_from`, `agent_id` y `unassigned`. Cada conversación trae `unread` y `active_handoff`. Consulta [Inbox](./inbox.md).
* **Asignar en lote.** `POST /conversations/assignments` asigna hasta 100 conversaciones y responde un resultado por conversación.
* **Traspasos.** `POST /conversations/{conversation_id}/handoff/resolve` devuelve la conversación al agente de IA o la deja con el miembro.
* **No leída.** `DELETE /conversations/{conversation_id}/read` marca una conversación como no leída.
* **Citar un mensaje.** `POST /conversations/{conversation_id}/messages` acepta `reply_to_message_id` en texto y archivos de WhatsApp.
* **Archivos recibidos.** `POST /conversations/{conversation_id}/messages/{message_id}/media` guarda en ese momento el archivo de un mensaje recibido y responde con su `url`.

**Webhooks.** Cambios compatibles con la v1.

* **Eventos nuevos.** `conversation.agent_changed`, `conversation.handoff_requested`, `conversation.handoff_resolved`, `contact.tags_changed`, `broadcast.completed`, `broadcast.failed`, `template.status_changed`, `workflow.execution_failed` y `knowledge_file.ready`. Consulta [Webhooks](./webhooks.md#eventos).
* **Campos nuevos en `data`.** `broadcast_id`, `template_id`, `workflow_id`, `workflow_execution_id` y `knowledge_file_id`, cada uno solo en sus eventos.
* **Más tipos de evento por webhook.** Un webhook acepta los 19 tipos de evento a la vez.

**Audiencias de campañas y workflows programados.** Cambios compatibles con la v1.

* **Campañas personalizadas.** `POST /broadcasts` acepta `mappings`, que llenan variables de la plantilla con los campos del contacto de cada destinatario y se guardan en la plantilla, como en el editor de campañas. Consulta [Campañas](./broadcasts.md).
* **Vista previa de la audiencia.** `POST /broadcasts/preview` cuenta a cuántos números llega una audiencia sin crear la campaña. Exige `broadcasts:read`.
* **Workflows programados.** `POST /workflows/{workflow_id}/header-media` define el archivo de encabezado de un workflow programado. `GET /workflows/{workflow_id}/reminders/preview` y `GET /workflows/{workflow_id}/reminders/history` muestran lo que un workflow de recordatorios de citas de Odoo enviará un día próximo y lo que envió un día pasado. Consulta [Workflows](./workflows.md#workflows-programados).

**Campañas.** Cambios compatibles con la v1.

* **Campañas.** `GET /broadcasts`, `POST /broadcasts` y `GET /broadcasts/{broadcast_id}` listan, crean y consultan campañas de WhatsApp con cuántos destinatarios hay en cada estado de entrega. Una campaña se envía ahora o en `scheduled_at`, hasta 7 días después, a un filtro de contactos, a contactos elegidos o a números. Consulta [Campañas](./broadcasts.md).
* **Cancelar y seguir.** `POST /broadcasts/{broadcast_id}/cancel` cancela una campaña programada antes de que empiece. `GET /broadcasts/{broadcast_id}/recipients` lista cada número y el estado de su mensaje.
* **Permisos nuevos.** `broadcasts:read` y `broadcasts:write`.

**Workflows.** Cambios compatibles con la v1.

* **Gestionar workflows.** `GET /workflows`, `POST /workflows`, `GET`, `PATCH` y `DELETE /workflows/{workflow_id}`, `POST /workflows/{workflow_id}/activate` y `POST /workflows/{workflow_id}/pause`. Ricky revisa cada definición con las reglas del editor de workflows. Consulta [Workflows](./workflows.md).
* **Ejecuciones.** `GET /workflows/{workflow_id}/executions` lista las ejecuciones de un workflow con su estado, intentos y errores.
* **Permisos nuevos.** `workflows:read` y `workflows:write`.

**Reportes.** Cambios compatibles con la v1.

* **Operaciones de reportes.** `GET /reports/dashboard`, `/reports/conversations`, `/reports/messages`, `/reports/responses`, `/reports/resolutions`, `/reports/team`, `/reports/broadcasts` y `/reports/ads` responden los números de cada pestaña de Reportes, con sus filtros y sus definiciones, para un período de días de America/Panama. Consulta [Reportes](./reports.md).
* **Permiso nuevo.** `reports:read`.

**Agentes de IA y conocimiento.** Cambios compatibles con la v1.

* **Agentes.** `GET /agents`, `POST /agents`, `GET`, `PATCH` y `DELETE /agents/{agent_id}` listan, crean, consultan, actualizan y archivan agentes de IA. `GET /agent-options` lista los modelos, las voces y las capacidades que aceptan. Exigen `agents:read` o `agents:write`.
* **Agente de una conversación.** `PATCH /conversations/{conversation_id}/agent` pone un agente a responder una conversación o, con `null`, apaga la IA. Exige `conversations:write`.
* **Conocimiento.** `/knowledge/locations` y `/knowledge/contacts` crean, consultan, actualizan y eliminan ubicaciones y contactos del directorio. `/knowledge/files` sube archivos en tres pasos, los consulta, los actualiza y los elimina. Exigen `knowledge:read` o `knowledge:write`. Consulta [Agentes y conocimiento](./agents-and-knowledge.md).

**Etiquetas, campos de contacto, búsqueda, lectura y respuestas rápidas.** Cambios compatibles con la v1.

* **Etiquetas.** `PATCH` y `DELETE /tags/{tag_id}` renombran, cambian de color y borran una etiqueta en todos los contactos. Exigen el permiso nuevo `tags:write`, que `POST /tags` ahora también acepta además de `contacts:write`.
* **Etiquetas en muchos contactos.** `POST /contacts/tags` agrega y quita las mismas etiquetas en hasta 100 contactos. `PATCH /conversations/{conversation_id}/tags` cambia las etiquetas del contacto de una conversación.
* **Campos de contacto.** `POST /contact-fields` y `DELETE /contact-fields/{field_id}` crean y borran campos personalizados.
* **Búsqueda.** `GET /conversations/search` y `GET /messages/search` buscan por texto. Los contactos se buscan con `GET /contacts?query=`.
* **Lectura.** `POST /conversations/{conversation_id}/read` marca una conversación como leída, como al abrirla en el inbox.
* **Respuestas rápidas.** `GET` y `POST /quick-replies`, `GET`, `PATCH` y `DELETE /quick-replies/{quick_reply_id}`, con los permisos nuevos `quick_replies:read` y `quick_replies:write`. Consulta [Etiquetas, campos, búsqueda y respuestas rápidas](./crm-and-inbox.md).

**Plantillas y números de WhatsApp.** Cambios compatibles con la v1.

* **Gestionar plantillas.** `POST /templates` envía una plantilla a revisión de Meta; `GET`, `PATCH` y `DELETE /templates/{template_id}` la leen con su estado de revisión, la editan y la eliminan. `POST /templates/validate` revisa un borrador con las reglas del editor de plantillas sin enviarlo. Consulta [Plantillas y números de WhatsApp](./whatsapp.md).
* **Números de WhatsApp.** `GET /whatsapp-numbers` y `GET /whatsapp-numbers/{channel_id}` devuelven el estado, la calidad y el límite de mensajes de cada número. Exigen `conversations:read`.
* **Componentes en el formato de Meta.** Las plantillas traen `components` con las claves de Meta, por ejemplo `example.body_text`. Antes, las claves internas llegaban en camelCase.
* **Permiso nuevo.** `templates:write`.

## 15 de octubre de 2026

**Webhooks inmediatos, eventos nuevos, archivos, mensajes sueltos, etiquetas y notas.** Cambios compatibles con la v1.

* **Webhooks inmediatos.** Ricky envía cada evento en cuanto ocurre, en segundos, y cada reintento a su hora. Antes los enviaba en pasadas cada 15 minutos.
* **Eventos nuevos.** `message.delivered`, `message.read`, `message.failed`, `contact.created` y `contact.updated`. Los eventos de contacto traen `contact_id` en `data`. Un webhook admite hasta 10 tipos de evento.
* **Importaciones de historial.** Los mensajes que trae una importación de historial ya no generan eventos `message.*`.
* **`Idempotency-Key` opcional.** Las escrituras ya no exigen la cabecera. Sin ella, la solicitud se ejecuta; con ella, un reintento no repite el efecto. Un valor fuera de rango recibe `400 invalid_input`; el código `missing_idempotency_key` ya no existe.
* **Herramientas de webhooks.** `POST /webhooks/{webhook_id}/test` envía un evento `webhook.test` y devuelve lo que contestó tu endpoint. `POST /webhooks/{webhook_id}/rotate-secret` cambia el secreto de firma; durante el plazo que elijas, cada entrega trae la firma nueva y la anterior.
* **Claves de organización.** Una clave sigue funcionando aunque quien la creó deje la organización. Solo la revocación y el vencimiento la terminan.
* **Enviar archivos.** `POST /conversations/{conversation_id}/messages` acepta `type: "media"` con la URL HTTPS pública de una imagen, un video, un audio o un documento. Ricky lo descarga y lo envía por WhatsApp o Instagram. Consulta [Enviar mensajes](./sending-messages.md#6-envía-un-archivo).
* **Leer un mensaje.** `GET /conversations/{conversation_id}/messages/{message_id}` devuelve un mensaje igual que la lista, con un `media.url` firmado de nuevo.
* **Crear etiquetas.** `POST /tags` crea una etiqueta de contacto. Exige `contacts:write`. Un nombre en uso recibe `409 conflict`.
* **Agregar notas.** `POST /contacts/{contact_id}/notes` agrega texto al final de las notas de un contacto y devuelve el contacto. Exige `contacts:write`.

## 14 de octubre de 2026

**Primera versión pública de la referencia de la API v1.**

* **Contrato publicado.** El documento OpenAPI 3.1 está en [`https://getricky.ai/openapi.json`](https://getricky.ai/openapi.json). Ricky lo genera desde el mismo contrato que valida cada solicitud. La referencia de esta documentación sale de ese documento.
* **Convenciones.** Solicitudes y respuestas usan JSON con campos en snake\_case. Un cuerpo con un campo desconocido recibe `400 invalid_input`.
* **Listas.** Toda lista responde `{ "data": [...], "next_cursor": ... }`. Consulta [Paginación](./pagination.md).
* **Errores.** Todo error responde `{ "error": { "code", "message", "param", "request_id" } }`, con un catálogo de códigos estable. Consulta [Errores](./errors.md).
* **Iniciar conversaciones.** `POST /conversations` envía una plantilla de WhatsApp a un teléfono y crea el contacto y la conversación si no existen.
* **Plantillas en conversaciones.** `POST /conversations/{conversation_id}/messages` acepta `type: "template"`.
* **Seguimiento de envíos.** Los envíos responden `202` con un envío. `GET /sends/{send_id}` informa si el proveedor lo aceptó y, cuando lo aceptó, el `message_id` del mensaje.
* **Filtros de contactos.** `GET /contacts` filtra por `query`, `tag_id`, `owner_user_id`, `lifecycle_stage` y `channel`.
* **Catálogos.** `GET /channels` lista los canales conectados. `GET /contact-fields` lista los campos personalizados que usan las claves de `custom_values`.
* **Webhooks.** El campo `data` de cada evento trae `conversation_id` y, en los eventos `message.*`, `message_id`.
