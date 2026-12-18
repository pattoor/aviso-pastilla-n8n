# Aviso de pastilla con Telegram y n8n

Automatización para enviar recordatorios diarios de medicación por Telegram, confirmar con un botón
directamente en el chat, enviar un recordatorio de seguimiento si no se confirma a tiempo, limpiar los
mensajes viejos y registrar todo en una tabla y un CSV. Incluye un bot de Telegram dedicado con menú
para consultar el historial.

## Qué hace

- **Aviso diario** a las 12:00 (hora Argentina) con un botón `✅ Ya la tome`.
- **Confirmación por callback**: al tocar el botón, Telegram notifica al bot y n8n registra la toma,
  edita el mensaje a `✅ Confirmado` y borra el recordatorio si existía. No requiere URL pública,
  Tailscale ni abrir puertos.
- **Recordatorio** a las 14:00 (2 h después) con el mismo botón si el aviso sigue pendiente.
- **Limpieza** a las 11:55: borra del chat el aviso y el recordatorio de 1 y 2 días atrás.
- **Registro**: tabla `med_pastilla` (fuente de verdad) y archivo `seguimiento-pastilla.csv`, que se
  regenera todos los días a las 23:55 y al abrir el webhook `/webhook/ayra-pill-csv`.
- **Menú del bot** (`/start` o `/menu`):
  - `💊 Pastilla` →
    - `📋 Último aviso`: muestra el último registro (aviso, fecha y estado).
    - `🗂️ Últimos 5 registros`: lista los últimos 5 avisos con su estado.
    - `⬅️ Volver` y `❌ Salir` (cierra/borra el mensaje del menú).
  - `❌ Salir` en el menú principal.

## Workflows en n8n

| Workflow | ID | Nodos | Qué hace |
|---|---|---|---|
| `AYRA - Pastilla (aviso + CSV)` | `X5It9YPSIVFQVzOD` | 28 | 4 horarios (11:55 limpieza, 12:00 aviso, 14:00 recordatorio, 23:55 CSV) + webhook `ayra-pill-csv`. Envía avisos y recordatorios con botones `callback_data: pill:ok:<fecha>`. |
| `AYRA Autom - Bot menu y router` | `LLUw4sH5YxCj4PJ3` | 35 | Polling de Telegram cada 5 s (`getUpdates`), menú principal/submenú, consultas al historial y confirmaciones por callback. |

### Cómo funciona el router

1. Un Schedule Trigger corre cada 5 segundos.
2. `Leer estado bot` lee el `offset` de Telegram desde la Data Table `bot_estado`.
3. `Telegram getUpdates` consulta novedades con ese offset.
4. `Clasificar updates` procesa como máximo un update por ejecución y calcula el offset siguiente;
   `Guardar offset` lo persiste antes de ejecutar acciones (evita procesar dos veces el mismo click).
5. Según la acción (`mostrar_menu`, `submenu_pastilla`, `consultar_ultimo`, `consultar_ultimos5`,
   `volver_menu`, `cerrar_menu`, `confirmar_pastilla`) se ejecutan los nodos correspondientes.
6. En la confirmación, `Marcar como confirmado` actualiza `med_pastilla` y luego un único nodo HTTP
   envía en paralelo `answerCallbackQuery`, `editMessageText` y (si corresponde) `deleteMessage`.

Los botones usan `callback_data`:

- `menu:pill`, `menu:main`, `menu:close`
- `pill:last`, `pill:last5`
- `pill:ok:AAAA-MM-DD`

El router solo atiende el chat configurado (`<CHAT_ID>`); ignora otros chats/usuarios.

## Estructura del proyecto

```
aviso-pastilla/
├── README.md                              ← este archivo
├── .gitignore                             ← ignora README-local.md
└── backups/
    ├── template-pastilla-n8n.json         ← plantilla sanitizada del workflow de pastilla
    └── template-bot-router-n8n.json       ← plantilla sanitizada del router del bot
```

Las plantillas no incluyen tokens, chat IDs ni secretos: usan los placeholders
`<TELEGRAM_BOT_TOKEN>` y `<CHAT_ID>`.

## Instalación (resumen)

1. Tener n8n **2.35.4 o superior** corriendo en Docker con el montaje de la carpeta y las variables:
   - `N8N_RESTRICT_FILE_ACCESS_TO=/home/node/.n8n-files;/aviso-pastilla`
   - volumen `./aviso-pastilla:/aviso-pastilla`
2. Crear la Data Table `med_pastilla` con las columnas: `fecha` (string), `indice` (number),
   `numero` (number), `message_id` (number), `estado` (string), `confirmado_at` (string),
   `aviso_final` (boolean), `aviso_final_message_id` (number), `aviso_final_borrado` (boolean),
   `borrado` (boolean).
3. Crear la Data Table `bot_estado` con columnas `clave` (string) y `offset` (number), y una fila:
   `clave = telegram`, `offset = 0`.
4. Crear un bot nuevo en BotFather, copiar el token y mandar `/start` al bot desde el chat destino.
5. Importar las dos plantillas y reemplazar en cada archivo:
   - `<TELEGRAM_BOT_TOKEN>` por el token del bot,
   - `<CHAT_ID>` por el chat ID destino.
   Si la instancia de n8n es nueva, verificar que los IDs de las Data Tables referenciadas en los nodos
   (`med_pastilla` y `bot_estado`) correspondan a las tablas creadas.
6. Publicar ambos workflows (*Publish* en la UI o
   `docker exec n8n n8n publish:workflow --id=<ID>`). Si se importa/publica por CLI hay que reiniciar
   n8n para que tome los cambios (`docker compose restart n8n`).
7. Verificar que ambos workflows queden activos, mandar `/menu` al bot y probar el menú. Al día
   siguiente verificar el aviso de las 12:00 y el recordatorio de las 14:00.

## Verificación rápida

- `/menu` en Telegram → menú con `💊 Pastilla` y `❌ Salir`.
- `💊 Pastilla` → `📋 Último aviso` / `🗂️ Últimos 5 registros` → `⬅️ Volver` / `❌ Salir`.
- En n8n → *Executions*, filtrar por el workflow del router para ver los ciclos de polling; para el
  historial de avisos filtrar por `AYRA - Pastilla (aviso + CSV)`.
- CSV en disco: `/home/pato/G7-SERVER/n8n-code/aviso-pastilla/seguimiento-pastilla.csv`.
- Webhook CSV: `POST/GET /webhook/ayra-pill-csv` (sigue disponible para consultar desde la red local o
  Tailscale; ya no es necesario para confirmar).

## Notas y límites

- El router hace polling cada 5 s, por lo que genera muchas ejecuciones cortas en n8n; n8n poda
  ejecuciones automáticamente (por defecto conserva las últimas 10 000). En la UI conviene filtrar por
  workflow. Aumentar el intervalo reduce ejecuciones pero agrega latencia.
- La confirmación usa `callback_data`; el aviso y el recordatorio deben ser enviados por el mismo bot
  que recibe los callbacks.
- El CSV se regenera completo desde `med_pastilla` en cada corrida (no es un log incremental).
- `ayra-pill-check` ya no existe: la confirmación no usa URL pública.
- Los datos sensibles (token, chat ID, datos personales) no forman parte de este repositorio.
