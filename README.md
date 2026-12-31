# JFiles — WorkSpace · JForms · Excel Virtual · XFire · Funciones (.fj) · Gema State

> **Licencia propietaria.** © 2026 Gema Corp (George + Maikel). Todos los derechos reservados. Prohibida su copia, distribución, modificación o uso comercial sin autorización expresa y por escrito de Gema Corp.

---

## 1. Identidad, origen y filosofía

### 1.1 Origen
- **Gema Corp** = empresa fundada por **George** y **Maikel** (dos hermanos: uno en Cuba, otro en EE. UU.).
- **Gema** = **Ge**orge + **Ma**ikel.
- **Mage** = **Ma**ikel + **Ge**orge (reverso; identidad complementaria para comunidad, moneda o sello).
- **JFile** (singular) = un archivo, script o módulo individual (p. ej. un `.fj`).
- **JFiles** (plural) = la aplicación/ecosistema completo que gestiona muchos JFiles.

### 1.2 Filosofía
- **Funciona donde otros no:** sin VPS obligatorio, sin tarjeta internacional obligatoria, **offline-first**, para conexiones intermitentes (Cuba/LATAM).
- **Infraestructura:** GitHub Pages + Firebase + Cloudflare Worker.
- **Control de acceso real:** **Worker + `access.xml`** (NO es gating de UX; es base real). Seguridad de datos: **Firebase Security Rules + App Check**.
- **Privado total:** el token GitHub no se expone; vive en secretos del Worker. No hay token read-only en cliente.
- **`firebase.json`**: está en el repo y es **público por diseño** (la `apiKey` pública; la seguridad está en las reglas).
- **Responsabilidad del usuario:** `pages/` y `firebase.json` son suyos; sus datos dependen de sus reglas de Firebase.

---

## 2. Módulos (visión completa)

| Módulo | Qué hace | Quién controla |
|---|---|---|
| **WorkSpace** | GitHub Action que genera `.../<name>` con JSON-LD, estructura base, `access.xml`, `workspace.js`, `firebase.json`. | Worker + Action |
| **JForms** | Formularios declarativos; Action que genera `.../forms/<name>`; envío a `forms/$id/submissions/`. | Worker + Action |
| **Excel Virtual** | Libro virtual con celdas (columnas, filas, fórmulas SUM/COUNT); export `.xlsx` en Pro. | Worker/Firebase |
| **XFire** | Administración de Realtime Database desde Android (ver/editar/borrar con auth). | Worker/Firebase |
| **Funciones (`.fj`)** | DSL embebido en Android; automatización local + HTTP + Firebase + Excel + Regex + Listas + triggers de SO. | App Android |
| **Gema State** | Economía (Gemas), tratos con escrow, reputación, moderación, vínculos, gobernanza. | Worker + Firebase |
| **Cloudflare Worker** | Control de acceso real (`access.xml`), API declarativa, funciones en Internet, secretos. | Gema Corp |

---

## 3. Arquitectura y despliegue

```text
docs/                         # ÚNICO directorio desplegado en GitHub Pages
  index.html                  # Página de entrada / router de páginas creadas
  runtime/workspace.js        # Kernel del runtime (inyectado vía Worker/API + caché IndexedDB)
  <name>/index.html           # WorkSpace creado por la GitHub Action (con JSON-LD)
  forms/<name>/index.html     # JForm creado por la GitHub Action (con JSON-LD)
pages/                        # Código de páginas del usuario (servido vía Worker/API)
  index.html
  business/UUID-0A-1B-2C/index.html
  <name>/...
  forms/<name>/...
_dev/                         # Sandbox local (NO se despliega)
.github/workflows/            # Deploy automático + validación (límites Free/Pro)
firebase.json                 # Público por diseño (apiKey pública; seguridad = Security Rules + App Check)
access.xml                    # Base real de control de acceso (evaluada por el Worker)
```

**Reglas de despliegue:**
- Solo se sirve `gemacorp.github.io/<name>` y `/forms/<name>`.
- **No hay `config/` público.**
- **Deploy automático** en Free y Pro.
- **`firebase.json`** está en el repo y es público por diseño.
- **`access.xml`** es la base real de control de acceso; **la evalúa el Worker**.
- **Privado total:** el token GitHub vive en secretos del Worker; no se expone en cliente.
- **`pages/`** y `firebase.json` son responsabilidad del usuario.

---

## 4. WorkSpace (profundo)

### 4.1 Qué es
**WorkSpace** es el flujo completo de publicación de una página en `gemacorp.github.io/<name>`. La **GitHub Action** genera automáticamente:
- la página bajo `gemacorp.github.io/<name>`,
- su **JSON-LD** (metadatos estructurados),
- la **estructura base** (HTML/config/runtime),
- `access.xml` y `workspace.js` necesarios,
- `firebase.json` (público por diseño).

### 4.2 Flujo de una petición (Worker)
1. El cliente pide `gemacorp.github.io/<name>/<ruta>`.
2. El **Worker** intercepta la petición.
3. El Worker verifica el **ID token de Firebase** en `Authorization: Bearer`.
4. El Worker evalúa **`access.xml`** contra la ruta y el `auth.id`.
5. Si `access.xml` deniega → **`403` / `forbidden`**.
6. Si permite → el Worker sirve la **página creada** (`200`).
7. La página creada se monta en iframe/WebView con `workspace.js` inyectado y globals: `Variable`, `auth`, `site`, `params`.

### 4.3 `access.xml` (semántica real)
- **NO es gating de UX**: es la base real de control de acceso evaluada por el Worker.
- Estructura:
```xml
<Face path="/business/:" face="/:"/>

<Path path="/business/:/new/:">
  <If condition="$auth.id == var(auth.id)">
    <True>Continue</True>
    <False>
      <Deny access/>
      <Page path="custom1.html"/>
    </False>
  </If>
</Path>
```
- `<Face>`: máscara/alias de ruta.
- `<Path>`: ruta o patrón (`:param` → `[^/]+`; wildcards `*`, `**`, `?` planificados).
- `<If>`: condición (`$auth.id`, `var(...)`, `params.*`).
- `<True>` / `<False>`: ramas.
- `<Deny access/>`: bloquea la ruta.
- `<Page path="..."/>`: página a mostrar en caso de denegación.
- Se recomienda `version="1"` en el root.

### 4.4 `workspace.js` (kernel)
- Se inyecta vía Worker/API + caché IndexedDB (ETag + commit SHA).
- Expone globals:
  - `Variable` (`setReference`, `getReference`, `getValue`, `setValue`).
  - `auth` (resuelto desde Firebase Auth).
  - `site` (desde configuración).
  - `params` (parámetros extraídos de la ruta).
- Resuelve `$auth.id` y `var(auth.id)`.
- Cachea `access.xml`, `workspace.js` y pages para uso offline.
- No confía en el contexto del iframe para funciones privilegiadas: valida `auth` de Firebase antes de actuar.

### 4.5 `firebase.json`
```json
{
  "projectId": "mi-app",
  "apiKey": "...",
  "authDomain": "mi-app.firebaseapp.com",
  "databaseURL": "https://mi-app.firebaseio.com",
  "appCheck": { "provider": "recaptcha-v3", "siteKey": "..." }
}
```
- Está en el repo y es **público por diseño**; la `apiKey` no es secreta.
- La seguridad real está en **Firebase Security Rules + App Check**.

### 4.6 Cloudflare Worker (profundo)
1. **Intercepta API y todo**: `/api/*`, `/forms/*`, `/<name>`, `.../forms/<name>`, etc.
2. Verifica **ID token de Firebase** en `Authorization: Bearer`.
3. Evalúa **`access.xml`** (cacheado en KV).
4. Devuelve **`200` / `403` / `forbidden`** según corresponda.
5. Sirve la página creada (WorkSpace o JForm) con `200`.
6. `/api/<nombre>/*` traduce endpoints declarativos a Firebase/HTTP, con CORS y rate limit.
7. **Secretos** (token GitHub, service account Firebase) viven en el Worker, nunca en cliente.
8. **Privado total:** no hay token read-only expuesto en cliente.

---

## 5. JForms (profundo)

### 5.1 Esquema declarativo
```json
{
  "name": "Concurso 2026-2027",
  "fields": [
    {
      "label": "Nombre con apellidos:",
      "input": {
        "type": "text",
        "required": true,
        "placeholder": "Ej: Ana Lucia",
        "props": ["TEXT(5,20)"]
      }
    },
    {
      "label": "Grupo al que perteneces:",
      "input": {
        "type": "select",
        "required": true,
        "options": ["7mo 1","7mo 2","7mo 3","7mo 4"]
      }
    }
  ]
}
```

### 5.2 Render, envío y URL
- Tipos: `text`, `email`, `number`, `date`, `tel`, `url`, `textarea`, `select`, `checkbox`.
- **Sin `id`:** la clave se genera por slug del `label` (`nombre_con_apellidos`, `grupo_al_que_perteneces`), con `_2` si se repite; o `campo_<idx>` si el label está vacío.
- `props`: `TEXT(min,max)` → `minLength`/`maxLength` + hint visual; futuras: `NUMBER(min,max)`, `EMAIL`, `URL`, `DATE(min,max)`, `REGEX(...)`.
- Envío: **`forms/$id/submissions/`** (Firebase RTDB), con validación local, reintentos (2) y estado visible.
- Modo prueba: `_prueba(datosJSONRecibidos)` y `_pruebaEjemplo()`.
- URL pública: `gemacorp.github.io/forms/<name>`.
- La GitHub Action genera la página del JForm con **JSON-LD** y estructura base.

---

## 6. Excel Virtual (profundo)

- Libro = nodo RTDB:
```json
excel/<user>/<book>/
  meta: { "name": "Ventas", "columns": ["fecha","producto","monto","cliente"] }
  rows/<row_id>: { "fecha": "2026-12-20", "producto": "Arroz", "monto": 150, "cliente": "Juan" }
  formulas: { "total": "SUM(monto)" }
```
- **Libro virtual con celdas** (columnas, filas, fórmulas SUM/COUNT).
- Free: 1 Excel Virtual (tabla RTDB, fórmulas simples).
- Pro: varios + exportación `.xlsx` real (SheetJS).
- Celdas extra canjeables por Gemas (1 Gema/celda).
- Visible en JFiles con caché offline + sync al reconectar.

---

## 7. XFire (profundo)

### 7.1 Qué es
**XFire** es el módulo de administración de **Realtime Database de Firebase** desde Android dentro de JFiles. Permite ver, editar y borrar nodos de la base de datos del usuario con su autenticación (Firebase Auth), sin abrir la consola web de Firebase.

### 7.2 Funciones
- **Ver** nodos de `Realtime Database` (árbol, JSON, búsqueda simple).
- **Editar** valores (strings, números, booleanos, objetos, listas).
- **Crear** nodos (push/put).
- **Borrar** nodos (con confirmación).
- **Autenticación** con Firebase Auth (el usuario solo ve su proyecto/datos permitidos por reglas).
- **Sincronización** en tiempo real con `onValue`/`onChildAdded` (RTDB listeners).
- **Offline** parcial: caché local + cola de cambios cuando vuelve la conexión.

### 7.3 Seguridad
- XFire **no tiene permisos propios**: usa las **Firebase Security Rules** del proyecto del usuario. Si el usuario dio acceso a su RTDB, XFire puede verlo; si no, no.
- XFire **no guarda credenciales de servicio**; usa el ID token de Firebase del usuario autenticado.
- XFire **no expone tokens** en cliente; todo va por Firebase SDK/Auth.
- **Auditoría**: registra en `xfire_log/<uid>` las operaciones (ver/editar/borrar) con timestamp (opcional).

### 7.4 Límites
- Es un **admin mínimo**, no una consola completa de Firebase (no reemplaza Firebase Console).
- No soporta Firestore (solo Realtime Database) en v1; Firestore en fase posterior.
- No permite cambiar reglas de seguridad desde la app (solo lectura/escritura de datos según reglas).

### 7.5 Rol en el ecosistema
- Útil para **devs** que quieren revisar/editar datos de su RTDB desde el móvil sin abrir la consola.
- Complementa a JForms/Excel Virtual: los datos que JForms guarda en `forms/$id/submissions/` pueden verse/editarse con XFire.
- Nicho, pero **coherente** con “todo en el móvil”.

---

## 8. JFile Scripting (`.fj`) (profundo)

### 8.1 Bloques y control
- Bloqueante (espera): `~> ... <~`.
- No bloqueante (callback): `≈> ... <≈`.
- Control: `VAR`, `PERSIST`, `FUNC`, `CALL`, `RETURN`, `IF/ELSE`, `FOR`, `WHILE`, `TRY/CATCH`, `WHEN`.

### 8.2 Primitivas
`NOTIFICATION`, `CONFIRM`, `LOG`, `CONNECT` (HTTP con timeout/retries), `FIREBASE.GET/SET/UPDATE`, `EXCEL.*`, `REGEX.*`, `LIST.*`, `GMAIL.SEND`, `MAPS.*`, `JOB.RUN/STATUS`, `SCHEDULE.CRON/INTERVAL`, `BLUETOOTH.SEND/PAIR`, `WIFI.CONNECT`, `SOUND.PLAY`, `VIBRATE`.

### 8.3 Triggers de SO (Android)
`WHEN AppOpened`, `WIFI Connected/Disconnected`, `BluetoothDeviceInRange`, `MusicPlaying`, `BatteryLow`, `ChargingStarted`, `NotificationReceived`, `SmsReceived`. Limitaciones documentadas: Doze mode, background limits, permisos peligrosos, batería.

### 8.4 Semántica clave
- `RETURN` sale de la función actual (en `≈>` solo del callback).
- `LEN()` solo strings/arrays; `KEYS()` para objetos.
- `DATA` como objeto con campos nombrados.
- Secrets en el Worker/config segura (no en cliente).
- Idempotencia: reintento de txid ya procesado = `RETURN true` (no-op exitoso).
- Filtros de API estructurados (`{field, op, value:"$auth.uid"}`), no strings evaluados en cliente.

### 8.5 Ejemplo de pago
`WHEN FormReceived` → `procesar_pago(DATA)` → validar campos → `validar_txid` → anti-replay → `CONNECT` bloqueante (TronGrid/Sui) → verificar contrato/destino/monto/confirmación → Excel → marcar txid + activar `premium: true` → notificar admin.

---

## 9. Gema State (profundo)

### 9.1 Moneda y precios
- **Gemas:** 1 SUI = 100 Gemas; 1 Gema = 0.01 SUI. No comprable con dinero real ni cripto; solo por referidos, tratos, logros y tarjetas.
- **Premium:** **2 SUI/USDC/mes** directo o **300 Gemas/mes** (canje). 1 mes = 1 trato típico (300 Gemas).
- **Menú cripto:** 2 SUI, 2 USDC (Sui/Solana), 0.02 SOL, 2 DAI/USDS/PYUSD/United Stables en red barata; **no TRON para $1.99** (comisión ~$2.25).

### 9.2 Referidos y tarjetas
- **Referido:** +30 Gemas cuando el amigo verifica email y crea su primer WorkSpace; +50 si crea JForm/paga. Tope 10/mes; caducidad 12 meses.
- **Tarjetas:** Amigo (30), +1 Action (100), +1 Excel (150), +X celdas (1/celda), +1 Mes Premium (300), +1 Función (120), +1 GB (200), Destacar (80), Prioridad soporte (50).

### 9.3 Logros
“¿Y esto que es?” (50), “Buen amigo” (50), “Trabajando, como se debe” (60), “A gusto y sin disgusto” (70), “Días de arduo esfuerzo” (60), “Obrero” (100 + 5 días Premium), “Cumplidor” (100), “Necesidad” (50), **“Hecho y derecho”** (40), “Buen pagador” (80), “Rey del trueque” (70), “Merezco un Oscar” (100), “Justiciero” (90), “Justicia por mano propia” (60), “Moderador en prueba” (80), “Árbitro justo” (150), “Milloneta” (solo insignia), “Cero strikes” (insignia + 100), “Excusa verificada” (80).
- **Sello “Hecho y Derecho”:** trato completado + verificado (escrow + verificación + pago justo); visible en perfil/trato/landing.

### 9.4 Tratos y escrow
- **Selecciones verificables:** catálogo cerrado `(verbo, recurso, params)`:
  - Verbos: `Creo`, `Configuro`, `Diseño`, `Select`.
  - Recursos: `workspace`, `jform`, `excel`, `function`, `access.xml`, `logo`, `portada`, `plantilla`, `card`.
- **Reconocedor mínimo:** Regex (params) + Clasificador keywords (verbo/recurso) + BNF (valida params y combos); el usuario **revisa/edita/confirma** antes de publicar; IA/LLM opcional.
- **Escrow:** `escrow/<job_id>` con gems/items/services; verificación automática en datos (`workspaces/<id>` publicado, `forms/<id>` activo, `excel` con columnas, `assets/logos` imagen, `access.xml` con `<Path>`).
- **Plazos:** dev entrega/corrige 7 días; negocio aprueba 3 días (si no y auto pasa → liberación automática); disputa → revisión manual 72h (release/refund/split).
- **Cancelaciones:** negocio con avance del dev → compensación automática según % verificado (techo 60%) + refund; dev “no domino” antes de empezar (0%, ≤24h, máx 2/mes) → sin penalización (✅ “cancelación honesta”); si ya empezó → 🔴 + compensación.

### 9.5 Justicia, reputación y telemetría
- **Telemetría mínima:** `last_seen_at`, `last_sync_at`, `activity_log` (30d), `connectivity_log`, `offline_queue_size`, `device_info`. Privacidad: solo Worker, admin y el propio usuario ven `activity_log`; perfil público solo símbolo y nota.
- **Ventana de justificación (48h):** veredictos ✅ verde (excusa verificada + plazo extra 3d + resumible), 🟠 parcial (revisión manual), 🔴 falso marcado, 🔴 normal (sin justificación).
- **Strikes:** 1 = 🟡 (se limpia con 2 tratos sin disputa); 2+ = 🔴 (permanente o rehabilitación manual 6 meses + 5 tratos). **Solo el Worker pone 🔴.**
- **Score:** `Score = 20 · (R_b+1)/(S+1)^2 · ln(T+3)/ln(50) · (0.4 + 0.6·σ(A))`, con `R_b` bayesiano (m=3), `T` tratos netos, `S` strikes capados a 5 (tolerancia cero: 1 strike ÷4), `A = min(días/30, 4)`; se recalcula por evento + cron diario; se muestra con desglose en el perfil.
- **Moderación participativa:** reportes verificados (30 Gemas; 10 parcial; 0 + 🟡 falso; límite 5/mes), moderadores (500 Gemas/mes + 30/caso; requisitos reputación ≥4.0, ≥5 tratos, sin 🔴/🟡; prueba 1 mes; ≥10 casos/mes), senior (1000–1500/mes), `moderation_log/<case_id>` auditable, apelaciones, fondo desde comisión 5–10%.

### 9.6 Vínculos y grupos
- **Familia:** Pro compartido, fondo común de Gemas, supervisión de menores, tarjetas sin tope entre miembros.
- **Trabajo:** escrow compartido, reparto por rol definido antes del trato (ej. 70/20/10), comisión 5–10%, portafolio de equipo.
- **Unión/Noviazgo (opt-in mutuo):** tarjetas ilimitadas, Gemas de regalo, vínculo visible solo si ambos aceptan, disolución libre; nombre neutro recomendado (“Unión/Vínculo especial”).
- **Grupos privados (MVP):** por invitación (`invite_code`), ≤20–50 miembros, chat RTDB con caducidad 30 días, compartir WorkSpace/JForm/Tarjeta; descubrimiento abierto opt-in en fases posteriores.
- **Tutor (opcional):** usuario completo con supervisión de menores (reportes, aprobaciones); límite 5–10 tutelados; sin documentos de identidad.

### 9.7 Gobernanza
- Se votan reglas sociales/económicas; **NO** se votan reglas de seguridad (escrow, verificación, antiabuso, límites de Gemas = Gema Corp).
- Peso del voto por reputación (no comprable con Gemas): nuevo 1; ≥5 tratos 2; ≥10 tratos 3; moderador 3; senior 4; 🔴 0; 🟡 1.
- Quórum 20 (reglas) / 10 (sanciones/apelaciones); duración 7d (72h sanciones); límite 2 propuestas/mes; prohibido comprar votos; `platform/governance_log`.

---

## 10. Límites Free vs Pro

| Feature | Free | Pro |
|---|---|---|
| Espacio | 100 MB global | 600 MB (500 + 100) |
| GitHub Actions/Workspace | 5 | 10 |
| Tiempo por ejecución Action | 30 s | 80 s |
| Deploy automático | ✅ | ✅ |
| Funciones en Internet | 3 (30s, ~100/día) | 10 (80s, ~1000/día) |
| Excel Virtual | 1 | Varios + export `.xlsx` |
| Prioridad/vitrina/reclutadores | Básico | Completo |
| Precio | $0 | 2 SUI/USDC/mes o 300 Gemas/mes |

**Pago:** SUI/USDC/SOL on-chain (Gem Wallet, QR + TX digest + verificación Worker) o Gemas; **Extensión de Negocio** (3–6 meses Pro a cambio de caso de estudio/referidos/feedback/pago futuro); **Reconocimiento de Trabajo** (límites ampliados + insignia + vitrina); **Canje de Gemas**; **Tarjeta de Amigo**.

---

## 11. Marca e identidad

| Marca | Origen | Uso |
|---|---|---|
| **Gema Corp** | Ge + Ma | Empresa (George + Maikel) |
| **JFiles** | JFile(s) | App/plataforma |
| **Gema State** | Gema + State | Estado digital/comunidad |
| **Gemas** | Gema | Moneda virtual |
| **Mage** | Ma + Ge | Reverso: moneda/comunidad/sello (“Mages”, “Mage Certified”) |
| **Hecho y Derecho** | — | Sello de trato completado + verificado |

- **Icono Gema Corp:** monograma G (exterior, abertura arriba-derecha) + aro interior + M ajustada + brazo en L; azul `#0D1B8C`; versiones 16/32/48/192/512 (16/32 simplificado).
- **Icono JFiles:** hexágono con `JF` + panal azul.
- **Paleta:** azul marino `#0D1B8C`, cian `#00B4D8`, blanco `#FFFFFF`, gris `#EEEEEE`; alertas 🟡 `#FBC02D`, 🔴 `#D32F2F`, ✅ `#2E7D32`.

---

## 12. Estado actual y roadmap

- **Inicio de JFiles:** 8 de noviembre de 2026.
- **Corte:** 20 de diciembre de 2026 (42 días).
- **Líneas actuales:** 6,845 líneas (~163/día); proyección 60,000 líneas a ritmo sostenido (~80–100/día → ~14 años, 20 MB).
- **Reparto objetivo:** +60k calidad; +2k en Funciones (`.fj`); +4k en Moderación/Workers.

**Roadmap:**
1. **MVP:** WorkSpace + JForms + Excel Virtual + referidos simples + perfil mínimo.
2. **Fase 2:** tratos con escrow + verificación automática + cancelación/compensación + reputación básica + Worker (403 + API Rest).
3. **Fase 3:** grupos privados + vínculos (Familia/Trabajo/Unión) + tutor + telemetría de justificación.
4. **Fase 4:** descubrimiento + reclutadores + tarjetas complejas + gobernanza.

**Proyecto paralelo:** **Asere** (revista estudiantil Android; `MainIniActivity.java` 1,335 líneas con `ListRecycleAdapter.getView()` 900 líneas — media, reacciones, comentarios paginados, TTS, PostCache offline 48h; splash con 3 videos FlipaClip `a`/`p`/`qbl`).

---

## 13. Reglas de oro

1. `access.xml` = **base real de control de acceso** (Worker); seguridad real = **Firebase Security Rules + App Check**.
2. **Privado total:** el token GitHub no se expone; vive en secretos del Worker. No hay token read-only en cliente.
3. **`firebase.json`** está en el repo y es público por diseño (apiKey pública).
4. Solo `gemacorp.github.io/<name>` y `/forms/<name>` en v1; sin self-hosted.
5. Las Gemas **no se compran ni canjean por dinero real/cripto fuera de JFiles**; solo recursos/servicios internos.
6. Todo trato de valor va con **escrow**; verificación automática en datos; selecciones verificables; confirmación humana.
7. Compensación automática al dev si el negocio cancela con avance verificado (techo 60%); cancelación honesta solo antes de empezar.
8. Justicia con telemetría + ventana 48h + ✅/🟠/🔴; **solo el Worker pone 🔴**.
9. Moderación participativa con Gemas auditables; voto por reputación, no por Gemas; reglas de seguridad no se votan.
10. Privacidad por defecto (opt-in), sin datos sensibles, tutor opcional, seguridad de menores.
11. MVP primero; calidad sobre cantidad (tests, módulos <300 líneas, Git atómico, doc), constancia sin quemarse.

---

## 14. Cómo contribuir (interno)

- Repositorio **privado** de Gema Corp; acceso solo a miembros autorizados.
- Issues/PRs con descripción clara y pruebas (tests o verificación manual documentada).
- No exponer tokens con escritura; no poner secretos en `pages/`; no saltar el escrow/verificación.
- Documentación en `docs/` (arquitectura, access.xml, fj, jforms, excel, xfire, worker, api, gema-state, tratos, justicia, moderación, gobernanza, vínculos, planes, roadmap, marca, faq, glosario, changelog).

---

## 15. Licencia propietaria

```text
Copyright (c) 2026 Gema Corp (George + Maikel). Todos los derechos reservados.

LICENCIA PROPIETARIA — GEMA CORP

Este software, su código fuente, documentación, diseños, marcas, logotipos,
iconos, arquitectura, protocolos (.fj, access.xml, api declarativa),
economía (Gemas, Gema State), textos y demás materiales asociados
(en adelante, "el Software") son propiedad exclusiva de Gema Corp y están
protegidos por las leyes de propiedad intelectual y tratados internacionales.

1. PROHIBICIONES.
   Queda estrictamente prohibido, sin autorización previa y por escrito de
   Gema Corp:
   a) copiar, reproducir, distribuir, publicar, sublicenciar, vender,
      alquilar, prestar o transferir el Software o cualquier parte de él;
   b) modificar, adaptar, traducir, descompilar, realizar ingeniería inversa
      o crear obras derivadas del Software;
   c) usar el Software para desarrollar productos o servicios competidores;
   d) usar las marcas, logotipos, iconos o nombres "Gema Corp", "JFiles",
      "WorkSpace", "Gema State", "Gemas", "Mage", "Hecho y Derecho"
      sin autorización expresa;
   e) extraer, reutilizar o redistribuir la arquitectura, protocolos o
      documentación con fines comerciales o públicos.

2. USO PERMITIDO.
   El Software se proporciona únicamente para uso interno de Gema Corp y de
   las personas expresamente autorizadas por escrito. Cualquier uso fuera de
   ese alcance requiere licencia separada.

3. PROPIEDAD INTELECTUAL.
   Todos los derechos de propiedad intelectual sobre el Software permanecen
   en Gema Corp. Nada en este documento transfiere titularidad alguna.

4. SIN GARANTÍA.
   EL SOFTWARE SE PROPORCIONA "TAL CUAL", SIN GARANTÍA DE NINGÚN TIPO,
   EXPRESA O IMPLÍCITA, INCLUYENDO, ENTRE OTRAS, GARANTÍAS DE COMERCIABILIDAD,
   IDONEIDAD PARA UN FIN PARTICULAR Y NO INFRACCIÓN. EN NINGÚN CASO GEMA CORP
   SERÁ RESPONSABLE DE DAÑOS DIRECTOS, INDIRECTOS, INCIDENTALES, ESPECIALES,
   EJEMPLARES O CONSECUENTES DERIVADOS DEL USO O IMPOSIBILIDAD DE USO DEL
   SOFTWARE.

5. TERMINACIÓN.
   Cualquier incumplimiento de esta licencia termina automáticamente los
   derechos otorgados, sin perjuicio de las acciones legales que correspondan.

6. LEY APLICABLE.
   Esta licencia se rige por las leyes aplicables en la jurisdicción de
   Gema Corp, sin perjuicio de normas imperativas de protección al consumidor
   o de orden público que resulten aplicables.

Para autorizaciones, licencias o consultas: contacto de Gema Corp.
```

**Gema Corp**
