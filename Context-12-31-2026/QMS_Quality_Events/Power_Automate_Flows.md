# QMS Quality Events: Power Automate flows

The app never sends email or runs scheduled work itself. Everything that has to happen outside a user's session is done by Power Automate flows, described here. Each flow has its own section; add a new section when a flow is built.

| Flow | Trigger | What it does | State |
|---|---|---|---|
| `QMS-QE_RecordEvents` | A new row in `LS_QE_Events` | Emails each event the app writes (step submitted, signature needed, return, assignment...) | Working on the dev site |
| `QMS-QE_DailyReminders` | Weekdays at 7:00 (Pacific time) | One summary email per person: complaints to acknowledge, escalated items, records waiting for their role, their open rows | Working on the dev site |
| `QMS-QE_CustomerEmails` | A row in `LS_QE_ClientContacts` with Channel `Email` and Status `Queued` | Sends the emails to clients written in the app, with their attachments, and sets `Sent` or `Failed` | Working on the dev site |

---

## Conventions

- **Names:** on the dev site each flow ends in `-dev` (`QMS-QE_RecordEvents-dev`). In production the names have no suffix.
- **Designer:** the flows are built in the new Power Automate designer with the Spanish interface. Action names are Spanish without accents. In expressions, spaces in an action name become underscores (`Obtener usuarios activos` is `Obtener_usuarios_activos`), so renaming an action breaks the expressions that use it.
- **Sender:** emails go out from the account that owns the flow's Office 365 Outlook connection.
- **People:** recipients come from `LS_QE_Users`, active users only (`Active eq 1`, up to 500). A person's roles are the `Roles` choices, matched by name against `NotifyRoles` / `PendingRoles` (roles separated by `; `). A user who is not active in `LS_QE_Users` gets nothing.
- **Links:** every email links to `QMS_QualityEvents.aspx?record=<RecordID>`, which opens that record (or a checklist's window).
- **Language:** the emails are in English, like the app's messages, pending the lab's review of the wording.
- **Test mode (dev):** while testing, every email goes to one test mailbox instead of the real people, with a yellow line at the top saying who it would have gone to. The daily summary also starts its subject with `[TEST]`. This lets the real people stay in `LS_QE_Users` (the app's pickers need them) without receiving anything.

---

## QMS-QE_RecordEvents

**Purpose:** send the email of each notification event. The app writes each event to `LS_QE_Events` already finished (subject in `Summary`, body in `Details`, recipients in `NotifyRoles` and `NotifyPeople`, and the `Link`), so the flow has one path for every event type: it never branches on `EventType`. A new event type in the app needs no change here.

**Trigger:** SharePoint "Cuando se crea un elemento" on `LS_QE_Events`.

**Actions:**

| # | Name | Action | What it does |
|---|---|---|---|
| 1 | `Nuevo evento` | Trigger: Cuando se crea un elemento | Starts on each new event row |
| 2 | `Inicializar varEmails` | Inicializar variable (Matriz) | The list of addresses, empty |
| 3 | `Obtener usuarios activos` | Obtener elementos (`LS_QE_Users`) | Filter `Active eq 1`, top 500 |
| 4 | `Para cada usuario` | Aplicar a cada uno | Over the active users |
| 5 | ↳ `Roles del usuario` | Seleccionar | The user's roles as plain names: `item()?['Value']` over `Roles` |
| 6 | ↳ `Tiene un rol notificado` | Condición | `length(intersection(body('Roles_del_usuario'), split(coalesce(triggerOutputs()?['body/NotifyRoles'], ''), '; ')))` is greater than 0 |
| 7 | ↳↳ `Agregar email del rol` | Anexar a variable de matriz (Verdadero) | Adds the user's `User` email |
| 8 | `Para cada persona` | Aplicar a cada uno | Over `NotifyPeople` (empty array when blank) |
| 9 | ↳ `Agregar email de persona` | Anexar a variable de matriz | Adds each person's email |
| 10 | `Destinatarios` | Filtrar matriz | From `union(varEmails, varEmails)` (removes repeats); keeps non-empty addresses that are not the event's author, so nobody is told about their own action |
| 11 | `Hay destinatarios` | Condición | `length(body('Destinatarios'))` greater than 0. Falso is empty: an event with nobody to tell is not sent, and its row stays `Sent` = No |
| 12 | ↳ `Cuerpo del correo` | Redactar | HTML body: a "QMS Quality Events" header, `Details` (escaped, line breaks as `<br>`), an "Open <RecordID>" button to `Link`, and a footer saying it was sent automatically |
| 13 | ↳ `Enviar correo` | Enviar un correo electrónico (V2) | To `join(body('Destinatarios'), ';')`, subject `Summary`, body from step 12 |
| 14 | ↳ `Marcar como enviado` | Enviar una solicitud HTTP a SharePoint | `MERGE` on the event row (`IF-MATCH: *`), body `{"Sent": true}` |

`Destinatarios`' condition (advanced mode):

```
@and(not(empty(item())), not(equals(toLower(item()), toLower(coalesce(triggerOutputs()?['body/Author/Email'], '')))))
```

**Recipients, in short:** everyone active with one of the event's roles, plus the people named on it, once each, minus whoever caused it. A person with several matching roles gets one email.

**Test mode:** `Enviar correo`'s To is the test mailbox, and `Cuerpo del correo` adds the yellow line `TEST: would be sent to <Destinatarios>` above the body. The actor is still left out, so an event whose only recipient is the tester sends nothing, as it would in production.

---

## QMS-QE_DailyReminders

**Purpose:** one email per active user on working days, with what is waiting for them. A user with nothing gets no email. It covers what the event emails cannot: deadlines passing with no one acting.

**Trigger:** Recurrence `Cada_dia`, weekly on Monday to Friday at 7:00, time zone Pacific Standard Time (chosen by the lab).

**What each person's email holds** (each section only when it has items):

| Section | Who gets it | Items |
|---|---|---|
| Complaints to acknowledge | Customer Support, Quality Assurance Manager and Laboratory Manager | Complaints still `New` after the next business day following receipt (`ReceivedDate`, or `Created` when empty) |
| Escalated: more than 1 business day past due | Quality Assurance Manager: every escalated record and open row. Everyone else: the escalated records they created, the escalated open rows of records they created, and, as a management review's chair, the escalated actions of the reviews they chair | Records and open rows whose due date is more than 1 business day past |
| Waiting for you | Holders of a role in the record's `PendingRoles`. For `Creator` and `Any`, the record's author. For `Investigator`, the person in the complaint's `Investigator` column or the corrective action's `CAOwner` | Open records, with their status, due date and a Due soon / Overdue / Escalated mark |
| Your open items | The row's `Responsible` | Open grid rows of open records, with their due date and mark |

The marks use the app's windows, in business days: **Due soon** is due within 3 business days (today included), **Overdue** is past due, **Escalated** is more than 1 business day past due. Business days skip weekends and the lab's holidays: January 1, July 4, the first Monday of September, the fourth Thursday of November and the Friday after it, and December 25 (one on a weekend gives no other day off). Each item links to its record.

**Actions:**

| Name | Action | What it does |
|---|---|---|
| `URL_de_la_app` | Redactar | The app's page address, used in every link |
| `Hoy` | Redactar | Today in Pacific time (`yyyy-MM-dd`) |
| `Dias_cercanos` | Seleccionar | The dates from today - 10 to today + 19 (`range(-10, 30)`, Asignar in text mode: `addDays(outputs('Hoy'), item(), 'yyyy-MM-dd')`) |
| `Dias_habiles` | Filtrar matriz | The business days among them (condition below) |
| `Habiles_hasta_hoy` | Filtrar matriz | The business days up to today, today included: its length gives today's place in `Dias_habiles` |
| `Limite_pronto` | Redactar | The day before the 4th business day after today: a due date on or before it is Due soon |
| `Limite_escalado` | Redactar | The business day before the last one up to today: a due date before it is Escalated |
| `Limite_acuse` | Redactar | The last business day before today: a complaint received before it and still `New` missed its acknowledgement |
| `Obtener_usuarios` | Obtener elementos (`LS_QE_Users`) | Active users, top 500 |
| `Config_registros` | Redactar | The main lists to read (see below) |
| `Iniciar_varRegistros` | Inicializar variable | Open records, empty |
| `Para_cada_lista_registros` | Aplicar a cada uno | Over `Config_registros` |
| ↳ `Leer_registros` | Enviar una solicitud HTTP a SharePoint | `GET` the list's items with the entry's `campos` and `expand`, top 5000 |
| ↳ `Normalizar_registros` | Seleccionar | One shape for every list: `id`, `spid`, `lista`, `tipo`, `estado`, `vence`, `etiqueta` (the mark), `acuse` (complaint not acknowledged in time), `roles` (`PendingRoles`), `autor`, `chair`, `investigador` (the complaint's assigned investigator or the corrective action's owner: `toLower(coalesce(item()?['Investigator']?['EMail'], item()?['CAOwner']?['EMail'], ''))`) |
| ↳ `Solo_abiertos` | Filtrar matriz | Drops records whose status is in the entry's `cerrados` |
| ↳ `Unir_registros`, `Guardar_registros` | Redactar, Establecer variable | Adds the open records to `varRegistros` |
| `Config_filas` | Redactar | The child grids to read (see below) |
| `Iniciar_varFilas`, `Para_cada_lista_filas` | Variable, Aplicar a cada uno | Same pattern for rows: `Leer_filas` reads rows whose "open" column is empty, `Normalizar_filas` gives `id` (the parent's ID), `padreId`, `padreLista`, `tipo`, `texto`, `vence`, `etiqueta`, `responsable` |
| `Claves_registros`, `Filas_abiertas` | Seleccionar, Filtrar matriz | Keeps only rows whose parent record is open; a corrective action at Action Planning gives an empty key, so its draft items wait until they are assigned: `if(and(equals(item()?['lista'], 'ca'), equals(toLower(item()?['estado']), 'action planning')), '', concat(item()?['lista'], ':', item()?['spid']))` |
| `Quejas_sin_acuse`, `Lineas_acuse`, `HTML_acuse` | Filtrar, Seleccionar, Redactar | The complaints-to-acknowledge list as HTML |
| `Registros_escalados`, `Filas_escaladas`, `Lineas_escaladas`, `HTML_escalados` | Filtrar, Seleccionar, Redactar | The escalated list as HTML |
| `Para_cada_usuario` | Aplicar a cada uno | Over the active users |
| ↳ `Correo_usuario`, `Roles_usuario` | Redactar, Seleccionar | The user's email (lowercase) and role names |
| ↳ `Mis_registros` | Filtrar matriz | Records for one of the user's roles, `Creator` / `Any` records the user created, or `Investigator` records the user was assigned to |
| ↳ `Mis_filas` | Filtrar matriz | Open rows where the user is Responsible |
| ↳ `Revisiones_que_preside`, `Ids_revisiones_que_preside`, `Escaladas_como_chair` | Filtrar, Seleccionar, Filtrar | Escalated review actions of the reviews the user chairs |
| ↳ `Registros_creados`, `Claves_creados`, `Escaladas_creadas` | Filtrar, Seleccionar, Filtrar | The records the user created, their keys (`lista:spid`), and the escalated records and open rows among them or under them |
| ↳ `Lineas_chair` | Seleccionar | The user's escalated section as HTML: `union()` of `Escaladas_como_chair` and `Escaladas_creadas`, so an item in both shows once |
| ↳ `Lineas_mis_registros`, `Lineas_mis_filas` | Seleccionar | The user's lists as HTML |
| ↳ `Contenido` | Redactar | The sections the user should see, by role |
| ↳ `Hay_algo_que_enviar` | Condición | Content not empty and the user has an email |
| ↳↳ `Cuerpo_del_correo` | Redactar | Greeting, date, the sections and a footer explaining the marks |
| ↳↳ `Enviar_resumen` | Enviar un correo electrónico (V2) | Subject `QMS daily summary – <date>` |

**`Config_registros`:** one entry per main list, with `clave` (the app's list key), `tipo` (the label in the email), `lista`, `campos`, `expand` and `cerrados` (its closing statuses, lowercase, with a plain hyphen):

| `clave` | List | `cerrados` |
|---|---|---|
| `complaints` | `LS_QP1201r01_Complaints` | closed - justified, closed - resolved, cancelled |
| `ncw` | `LS_QP1301r01_NonconformingWork` | closed, cancelled |
| `ca` | `LS_QP1601r01_CorrectiveActions` | closed - effective, closed - not effective, cancelled |
| `risks` | `LS_QP1501r01_ActionPlans` | closed - effective, closed - not effective, rejected, cancelled |
| `ofi` | `LS_QP1503r01_Improvement` | implemented, promoted to action plan, deferred, rejected, cancelled |
| `audits` | `LS_QP1701r01_AuditNotification` | completed, cancelled |
| `programme` | `LS_QP1704r01_AuditProgram` | completed, superseded |
| `reviews` | `LS_QP1801r01_ManagementReview` (also reads `Chair`) | closed |
| `reports` | `LS_QP1703r01_AuditReport` | closed, cancelled |

Only the first five read `DueDate`; complaints also read `ReceivedDate` and `Created` for the acknowledgement rule, and `Investigator/EMail` (with `Investigator` in `expand`) for the assigned investigator. Corrective actions also read `CAOwner/EMail` (with `CAOwner` in `expand`) for their owner.

`Dias_habiles`' condition keeps a date that is not a weekend or a lab holiday (the app's `isHoliday()`):

```
@and(not(contains(createArray(0, 6), dayOfWeek(item()))), not(contains(createArray('01-01', '07-04', '12-25'), substring(item(), 5, 5))), not(and(equals(substring(item(), 5, 2), '09'), equals(dayOfWeek(item()), 1), lessOrEquals(int(substring(item(), 8, 2)), 7))), not(and(equals(substring(item(), 5, 2), '11'), equals(dayOfWeek(item()), 4), greaterOrEquals(int(substring(item(), 8, 2)), 22), lessOrEquals(int(substring(item(), 8, 2)), 28))), not(and(equals(substring(item(), 5, 2), '11'), equals(dayOfWeek(item()), 5), greaterOrEquals(int(substring(item(), 8, 2)), 23), lessOrEquals(int(substring(item(), 8, 2)), 29))))
```

The limits are places in `Dias_habiles`, counted from the length of `Habiles_hasta_hoy` (`L`):

| Compose | Expression |
|---|---|
| `Limite_pronto` | `addDays(body('Dias_habiles')[add(length(body('Habiles_hasta_hoy')), 3)], -1, 'yyyy-MM-dd')` (item `L + 3` is the 4th business day after today) |
| `Limite_escalado` | `body('Dias_habiles')[sub(length(body('Habiles_hasta_hoy')), 2)]` |
| `Limite_acuse` | `body('Dias_habiles')[sub(length(body('Habiles_hasta_hoy')), if(equals(last(body('Habiles_hasta_hoy')), outputs('Hoy')), 2, 1))]` |

The marks in `Normalizar_registros` and `Normalizar_filas` compare each due date with them: before `Limite_escalado` is Escalated, before `Hoy` is Overdue, on or before `Limite_pronto` is Due soon. `acuse` is a complaint still `New` whose `ReceivedDate` (or `Created`) is before `Limite_acuse`:

```
and(equals(items('Para_cada_lista_registros')?['clave'], 'complaints'), equals(item()?['Status'], 'New'), less(take(coalesce(item()?['ReceivedDate'], item()?['Created'], ''), 10), outputs('Limite_acuse')))
```

`Solo_abiertos`' condition turns the status's en dash into a hyphen and lowercases it before comparing:

```
@not(contains(items('Para_cada_lista_registros')?['cerrados'], toLower(replace(coalesce(item()?['estado'], ''), decodeUriComponent('%E2%80%93'), '-'))))
```

Records are open by their status, not by `PendingRoles`: an open record with an empty `PendingRoles` (nobody acts at its status) still counts for the escalated list and its rows.

**`Config_filas`:** one entry per child grid, with `padre` (the parent lookup), `padreLista`, `texto` (the row's text), `vence` (its due date) and `abierto` (the column that, once filled, closes the row):

| Row | List | Parent | Due | Closed when filled |
|---|---|---|---|---|
| Action item | `LS_QP1601r01b_ActionItems` | `CARRef` (ca) | `ScheduledDate` | `SubmittedDate` (marked as done) |
| Effectiveness control | `LS_QP1601r01c_EffectivenessControls` | `CARRef` (ca) | `ReviewDate` | `ActualDate` |
| Deliverable | `LS_QP1501r01b_Deliverables` | `PlanRef` (risks) | `ScheduledDate` | `ActualDate` |
| Audit finding | `LS_QP1703r01a_Findings` | `ReportRef` (reports) | `ProposedClosingDate` | `ConfirmationOfClosing` |
| Review action | `LS_QP1801r01b_ReviewOutputs` | `ReviewRef` (reviews) | `DueDate` | `ClosedDate` |

`Mis_registros`' condition:

```
@or(greater(length(intersection(split(item()?['roles'], '; '), body('Roles_usuario'))), 0), and(contains(createArray('Creator', 'Any'), item()?['roles']), equals(item()?['autor'], outputs('Correo_usuario'))), and(contains(split(item()?['roles'], '; '), 'Investigator'), equals(item()?['investigador'], outputs('Correo_usuario'))))
```

`Escaladas_creadas` reads `union(body('Registros_escalados'), body('Filas_escaladas'))` and keeps what the user created, or whose parent they created:

```
@or(equals(item()?['autor'], outputs('Correo_usuario')), contains(body('Claves_creados'), concat(item()?['padreLista'], ':', item()?['padreId'])))
```

**Test mode:** `Enviar_resumen`'s To is the test mailbox, the subject starts with `[TEST]`, and `Cuerpo_del_correo` adds the yellow line `TEST: would be sent to <user>`. One email arrives per user who would get one. To try it at any time, use **Probar > Manualmente**.

**Kept in step with the app:** this flow repeats rules the app holds in its code. When one of them changes in the app, change the flow too:

| In the app | In the flow |
|---|---|
| `CLOSED_STATUSES` (a list's closing statuses) | `cerrados` in `Config_registros` |
| `MY_ITEMS` (the grids read for open items, and when a row is open) | `Config_filas`, and `Claves_registros` for action items of a plan not assigned yet |
| `ESCALATION` (3 and 1 business days) | `Limite_pronto`, `Limite_escalado`, and the texts in `Contenido` and `Cuerpo_del_correo` |
| `isHoliday()` (the lab's holidays) | `Dias_habiles`' condition |
| `ackDue()` (next business day after receipt) | `Limite_acuse` and `acuse` in `Normalizar_registros` |
| `PendingRoles` values (`Creator`, `Any`, `Investigator`), the complaint's `Investigator` column and the corrective action's `CAOwner` | `Mis_registros`, `investigador` in `Normalizar_registros`, `campos` in `Config_registros` |
| A new main list, or a new grid with a Responsible | A new entry in `Config_registros` or `Config_filas` |
| A renamed role in `LS_QE_Users` | The role names in `Contenido` (Customer Support, Laboratory Manager, Quality Assurance Manager) |
| Who acknowledges complaints (`STEPS`) | The roles that get "Complaints to acknowledge" in `Contenido` |

---

## QMS-QE_CustomerEmails

**Purpose:** send the emails to clients that the app queues. Each email is written in the app by a person (from a template, edited, with a Cc and attachments) and saved as a row of `LS_QE_ClientContacts` with Channel `Email`, Status `Queued` and its final text, so the flow sends it as it is: it never builds or changes the text. It works like the CRM's Outbox Sender, with the attachments read from `LS_QE_Files`.

**Trigger:** SharePoint "Cuando se crea o se modifica un elemento" on `LS_QE_ClientContacts`.

- **Trigger condition** (Configuración, Condiciones del desencadenador): only queued emails start a run, so `Logged` rows (contacts made another way) and the flow's own updates to `Sent` or `Failed` do not:

  ```
  @and(equals(triggerOutputs()?['body/Channel/Value'], 'Email'), equals(triggerOutputs()?['body/Status/Value'], 'Queued'))
  ```

- **Concurrency control** on, degree of parallelism 1: one email at a time.

**Actions:**

| # | Name | Action | What it does |
|---|---|---|---|
| 1 | `Contacto en cola` | Trigger: Cuando se crea o se modifica un elemento | Starts on each queued email |
| 2 | `Inicializar varAdjuntos` | Inicializar variable (Matriz) | The attachments, empty (`[]`) |
| 3 | `Hay adjuntos` | Condición | `empty(trim(coalesce(triggerOutputs()?['body/AttachmentNames'], '')))` is equal to `false`. Falso is empty |
| 4 | ↳ `Para cada adjunto` | Aplicar a cada uno (Verdadero) | Over `split(trim(triggerOutputs()?['body/AttachmentNames']), decodeUriComponent('%0A'))`, one file name per line, one at a time |
| 5 | ↳↳ `Contenido del adjunto` | Obtener contenido de archivo mediante la ruta de acceso (SharePoint) | Path `concat('/', triggerOutputs()?['body/AttachmentFolder'], '/', trim(items('Para_cada_adjunto')))`: the app stores the folder without its leading `/` (e.g. `LS_QE_Files/CMP26039`). Infer content type: Sí |
| 6 | ↳↳ `Agregar adjunto` | Anexar a variable de matriz | Adds `addProperty(addProperty(json('{}'), 'Name', trim(items('Para_cada_adjunto'))), 'ContentBytes', body('Contenido_del_adjunto'))` to `varAdjuntos` |
| 7 | `Cuerpo del correo` | Redactar | The email's HTML: `coalesce(triggerOutputs()?['body/BodyHtml'], '')` |
| 8 | `Enviar correo` | Enviar un correo electrónico (V2) | To `ToEmail`, CC `CcEmail`, subject `Title`, body the output of step 7, Responder a `RequestedByEmail` (replies go to whoever wrote it), attachments the whole `varAdjuntos` array ("Cambiar a toda la matriz"), importance Normal |
| 9 | `Marcar como enviado` | Enviar una solicitud HTTP a SharePoint | After step 8 succeeds: `Status` `Sent` and `SentDate` now |
| 10 | `Marcar como fallido` | Enviar una solicitud HTTP a SharePoint (parallel branch to step 9) | After step 8 fails, times out or is skipped (Ejecutar después: Error, Tiempo de espera agotado, Se omitió): `Status` `Failed` and the `ErrorMessage` |

Steps 9 and 10 update only those columns of the row, with `POST`, these headers and the Uri:

| Clave | Valor |
|---|---|
| `Content-Type` | `application/json;odata=nometadata` |
| `IF-MATCH` | `*` |
| `X-HTTP-Method` | `MERGE` |

```
concat('_api/web/lists/getbytitle(''LS_QE_ClientContacts'')/items(', triggerOutputs()?['body/ID'], ')')
```

`Marcar como enviado`'s body:

```
string(addProperty(addProperty(json('{}'), 'Status', 'Sent'), 'SentDate', utcNow()))
```

`Marcar como fallido`'s body:

```
string(addProperty(addProperty(json('{}'), 'Status', 'Failed'), 'ErrorMessage', if(equals(actions('Enviar_correo')?['status'], 'Skipped'), 'An attachment could not be read: see the flow run history.', coalesce(outputs('Enviar_correo')?['body']?['error']?['message'], 'Send failed: see the flow run history.'))))
```

**Notes:**

- **Attachments:** each one is the whole file object returned by step 5, not its `$content` text. Passing only the text makes Outlook encode it again, and the file arrives corrupted.
- **Failures:** the app shows `ErrorMessage` on the contact's card after "Not sent:".
  - A file that cannot be read (deleted or renamed after queuing): `Hay adjuntos` fails, steps 7 and 8 are skipped, and step 10 writes "An attachment could not be read".
  - Outlook refusing the email: step 10 writes Outlook's own message. An empty (0 B) file gives "Attachment name and content bytes cannot be null or empty".
- **No loop:** the flow updates the row it was started by, which is a change, but the trigger condition drops it, since the row is no longer `Queued`. The designer gives no loop warning here (it cannot see the list inside the Uri, unlike "Actualizar elemento"), so the condition must stay as it is.
- **Sending again:** a row is sent once. Setting a `Failed` row back to `Queued` in SharePoint sends it again. A row that stays `Queued` (if step 9 or 10 fails) is only sent again when someone edits it.
- **Older rows:** the trigger sees only rows created or changed after the flow is turned on.
- **Sender:** the account that owns the flow's Office 365 Outlook connection, as in the CRM. "Actualizar elemento" is not used because it would need every required column of the list again, the `RequestedBy` person included.

**Test mode:** `Enviar correo`'s To is the test mailbox and its CC is empty, so neither the client nor the Cc gets anything. `Cuerpo del correo` adds a yellow line above the email saying who it would have gone to:

```
concat('<div style="background:#fff3cd;border:1px solid #f0c36d;padding:8px 12px;margin-bottom:12px;font-family:Arial,sans-serif;font-size:13px">TEST: would be sent to ', coalesce(triggerOutputs()?['body/ToEmail'], ''), if(empty(triggerOutputs()?['body/CcEmail']), '', concat(', Cc ', triggerOutputs()?['body/CcEmail'])), '</div>', coalesce(triggerOutputs()?['body/BodyHtml'], ''))
```

The subject is not changed (no `[TEST]` prefix), and Responder a and the attachments are the same as in production.

---

## Go-live

For each flow, in production:

1. Import the flow (or build it again) as `QMS-QE_<Name>` without `-dev`, and set its SharePoint and Outlook connections to the production account.
2. Point every SharePoint action at the production site. In `QMS-QE_DailyReminders`, also change `URL_de_la_app` to the production page.
3. Leave test mode:
   - `QMS-QE_RecordEvents`: set `Enviar correo`'s To back to `join(body('Destinatarios'), ';')`, and remove the yellow TEST line from `Cuerpo del correo`.
   - `QMS-QE_DailyReminders`: set `Enviar_resumen`'s To back to `outputs('Correo_usuario')`, remove the `[TEST]` subject prefix, and remove the yellow TEST line from `Cuerpo_del_correo`.
   - `QMS-QE_CustomerEmails`: set `Enviar correo`'s To to `ToEmail` and its CC to `CcEmail` (dynamic, from the trigger), and `Cuerpo del correo`'s input to `coalesce(triggerOutputs()?['body/BodyHtml'], '')`.
4. Check that the production `LS_QE_Users` has the right people active, with their roles: they are the recipients.
5. Before turning the dev flows' test mode off (if ever), cancel or close the demo records on the dev site, or their events and reminders will reach the real people listed on them, and delete the test emails still `Queued` in `LS_QE_ClientContacts`, or editing one would send it to its client.
