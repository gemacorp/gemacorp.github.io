# JFiles

> **Licencia propietaria.** © 2026 Gema Corp (George + Maikel). Todos los derechos reservados. Prohibida su copia, distribución, modificación o uso comercial sin autorización expresa y por escrito de Gema Corp.

---

## 1. Gema Corp y el origen de JFiles

**Gema Corp** es una empresa tecnológica creada por **George** y **Maikel** (dos hermanos: uno en Cuba, otro en EE. UU.). El nombre **Gema** es la unión de **Ge + Ma**; el reverso **Mage = Ma + Ge** se usa como identidad complementaria (comunidad, moneda o sello).

**JFiles** es el ecosistema/plataforma:
- **JFile (singular):** un archivo, script o módulo individual (por ejemplo, un script `.fj`).
- **JFiles (plural):** la aplicación/plataforma completa que gestiona muchos JFiles.

Pensado para funcionar **donde otros no**: sin VPS obligatorio, sin tarjeta internacional obligatoria, **offline-first**, y sobre infraestructura gratuita (GitHub Pages + Firebase + Cloudflare Worker). La seguridad real está en **Firebase Security Rules + App Check**; `access.xml` es gating de UX (y base para `403` real en el Worker).

---

## 2. Módulos

| Módulo | Qué hace |
|---|---|
| **WorkSpace** | Publica páginas en `gemacorp.github.io/<nombre>` con router, `access.xml` y `workspace.js`. |
| **JForms** | Formularios declarativos que guardan en Firebase y alimentan Excel Virtual. |
| **Excel Virtual** | Tabla en Firebase RTDB con columnas, filas y fórmulas simples; export `.xlsx` en Pro. |
| **XFire** | Administración de Realtime Database desde Android. |
| **Funciones (`.fj`)** | DSL embebido en Android para automatización local (HTTP, Firebase, Excel, Regex, Listas, triggers de SO). |
| **Gema State** | Estado digital: economía (Gemas), tratos con escrow, reputación, moderación, vínculos y gobernanza. |
| **Cloudflare Worker (fase 2)** | `403` real según `access.xml`, API Rest declarativa, funciones en Internet. |
| **Lix / Optix (futuro)** | Protocolo `lix://` para registro/control de dispositivos; navegador `ox://` para contenido local/indexado. |

---

## 3. Arquitectura de carpetas y despliegue

```text
docs/                         # ÚNICO directorio desplegado en GitHub Pages
  index.html                  # Router central (fallback 404 -> index.html?rute=...)
  404.html                    # Redirección (noindex) al router
  runtime/workspace.js        # Kernel del runtime (se inyecta vía API + caché IndexedDB)
  lix/                        # Panel del protocolo Lix (futuro)
config/                       # Configuración declarativa (pública por diseño)
  config.json                 # Metadatos + flag enforcement + token GitHub read-only
  access.xml                  # Reglas de rutas / gating UX (base para Worker)
  firebase.json               # Config del backend del usuario (apiKey pública por diseño)
  services.json               # API keys del usuario (Gmail, Maps, etc.)
pages/                        # Código de páginas del usuario (servido vía API + iframe o Worker)
  index.html
  business/UUID-0A-1B-2C/index.html
  forms/<nombre>/...
  <nombre>/...                # URL pública: gemacorp.github.io/<nombre>
_dev/                         # Sandbox local (NO se despliega)
.github/workflows/            # Deploy automático + validación de configs (límites Free/Pro)
```

**Reglas de despliegue:** solo se sirve `gemacorp.github.io/<nombre>` y `/forms/<nombre>`; no self-hosted en v1; deploy automático en Free y Pro; token GitHub read-only fine-grained rotativo (pool de hasta 5) visible en cliente por diseño (repos públicos); `pages/` y `firebase.json` son responsabilidad del usuario.

---

## 4. WorkSpace

### 4.1 Qué es
Capa de publicación web y router de JFiles. Permite crear páginas funcionales bajo `gemacorp.github.io/<nombre>` sin servidor, sin VPS y sin tarjeta. Cada WorkSpace tiene su `config.json`, `access.xml`, `pages/` y runtime `workspace.js`.

### 4.2 Flujo de una petición (modo cliente)
1. El cliente pide `gemacorp.github.io/<nombre>/<ruta>`.
2. `docs/index.html` intercepta (fallback 404 + query disfrazado con `history.replaceState`).
3. Se cargan `config/access.xml` y `config/config.json` (desde caché IndexedDB o API GitHub).
4. Se evalúa `access.xml` para la ruta:
   - `<Face>` aplica alias/máscara.
   - `<Path>` evalúa `<If condition="$auth.id == var(auth.id)">`:
     - `<True>Continue</True>` → permite.
     - `<False><Deny access/><Page path="custom1.html"/></False>` → deniega y muestra página alternativa.
5. Si permite:
   - Se inyecta `workspace.js` (vía API GitHub o caché) en el iframe.
   - Se carga la página (`pages/.../index.html`) vía GitHub API (o Worker).
   - Se monta en iframe (`srcdoc`/blob) con globals: `Variable`, `auth`, `site`, `params`.
6. Si deniega: se muestra `custom1.html` sin pedir el recurso real.

### 4.3 `config/access.xml`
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
- Se inyecta vía GitHub API + caché IndexedDB (ETag + commit SHA).
- Expone globals:
  - `Variable` (`setReference`, `getReference`, `getValue`, `setValue`).
  - `auth` (resuelto desde Firebase Auth).
  - `site` (desde `config.json`).
  - `params` (parámetros extraídos de la ruta).
- Resuelve `$auth.id` y `var(auth.id)`.
- Cachea `access.xml`, `config.json`, `workspace.js` y pages para uso offline.
- No confía en el contexto del iframe para funciones privilegiadas: valida `auth` de Firebase antes de actuar.

### 4.5 `config/config.json`
```json
{
  "site": { "space_name": "Business", "space_id": "uuid-a0-B1-c2" },
  "runtime": {
    "github_token": "ghp_xxx_readonly",
    "github_repo": "usuario/repo",
    "enforcement": "client"
  }
}
```
- `enforcement`: `"client"` (gating UX) o `"edge"` (Worker con 403 + API).

### 4.6 `config/firebase.json`
```json
{
  "projectId": "mi-app",
  "apiKey": "...",
  "authDomain": "mi-app.firebaseapp.com",
  "databaseURL": "https://mi-app.firebaseio.com",
  "appCheck": { "provider": "recaptcha-v3", "siteKey": "..." }
}
```
- La `apiKey` no es secreta; la seguridad real está en **Firebase Security Rules + App Check**.

### 4.7 Flujo en modo edge (Cloudflare Worker, fase 2)
1. El Worker intercepta `/pages/*` y `/api/<nombre>/*`.
2. Verifica **ID token de Firebase** en `Authorization: Bearer`.
3. Evalúa `access.xml` (cacheado en KV).
4. Si pasa → pide HTML a GitHub API (token en secret) y devuelve `200`.
5. Si no → `403` (o redirige a `custom1.html`).
6. `/api/<nombre>/*` traduce endpoints declarativos a Firebase/HTTP, con CORS, rate limit y verificación de token.

---

## 5. JForms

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

### 5.2 Render dinámico
- Tipos: `text`, `email`, `number`, `date`, `tel`, `url`, `textarea`, `select`, `checkbox`.
- **Sin `id`:** la clave se genera por slug del `label` (`nombre_con_apellidos`, `grupo_al_que_perteneces`), con `_2` si se repite; o `campo_<idx>` si el label está vacío.
- `props`: `TEXT(min,max)` → `minLength`/`maxLength` + hint visual; futuras: `NUMBER(min,max)`, `EMAIL`, `URL`, `DATE(min,max)`, `REGEX(...)`.
- Envío: `POST forms/<id>/submissions.json` con `{ ...datos, _enviado: Date.now(), _form: formId }`, validación local, reintentos (2) y estado visible (`#estado` ok/error/info).
- Modo prueba: `_prueba(datosJSONRecibidos)` y `_pruebaEjemplo()`.
- URL: `gemacorp.github.io/forms/<nombre>?form=<id>`.

---

## 6. Excel Virtual

- Libro = nodo RTDB:
```json
excel/<user>/<book>/
  meta: { "name": "Ventas", "columns": ["fecha","producto","monto","cliente"] }
  rows/<row_id>: { "fecha": "2026-12-20", "producto": "Arroz", "monto": 150, "cliente": "Juan" }
  formulas: { "total": "SUM(monto)" }
```
- Free: 1 Excel Virtual (tabla RTDB, fórmulas simples SUM/COUNT).
- Pro: varios + exportación `.xlsx` real (SheetJS).
- Celdas extra canjeables por Gemas (1 Gema/celda).
- Visible en JFiles con caché offline + sync al reconectar.

---

## 7. XFire

- Control de Realtime Database de Firebase desde Android (ver/editar/borrar con auth).
- Versión mínima (no consola completa); nicho para devs.

---

## 8. JFile Scripting (`.fj`)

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
- Secrets en `config/services.json` (`CONFIG.direccion`, `CONFIG.api_key`).
- Idempotencia: reintento de txid ya procesado = `RETURN true` (no-op exitoso).
- Filtros de API estructurados (`{field, op, value:"$auth.uid"}`), no strings evaluados en cliente.

### 8.5 Ejemplo de pago
`WHEN FormReceived` → `procesar_pago(DATA)` → validar campos → `validar_txid` → anti-replay → `CONNECT` bloqueante (TronGrid/Sui) → verificar contrato/destino/monto/confirmación → Excel → marcar txid + activar `premium: true` → notificar admin.

---

## 9. Gema State

### 9.1 Moneda y precios
- **Gemas:** 1 SUI = 100 Gemas; 1 Gema = 0.01 SUI. No comprable con dinero real ni cripto; solo por referidos, tratos, logros y tarjetas.
- **Premium:** **2 SUI/USDC/mes** directo o **300 Gemas/mes** (canje). 1 mes = 1 trato típico (300 Gemas).
- **Menú cripto:** 2 SUI, 2 USDC (Sui/Solana), 0.02 SOL, 2 DAI/USDS/PYUSD/United Stables en red barata; **no TRON para $1.99** (comisión ~$2.25).

### 9.2 Referidos y tarjetas
- **Referido:** +30 Gemas cuando el amigo verifica email y crea su primer WorkSpace; +50 si crea JForm/paga. Tope 10/mes; caducidad 12 meses.
- **Tarjetas:** Amigo (30), +1 Action (100), +1 Excel (150), +X celdas (1/celda), +1 Mes Premium (300), +1 Función (120), +1 GB (200), Destacar (80), Prioridad soporte (50).

### 9.3 Logros (destacados)
- “¿Y esto que es?” (50), “Buen amigo” (50), “Trabajando, como se debe” (60), “A gusto y sin disgusto” (70), “Días de arduo esfuerzo” (60), “Obrero” (100 + 5 días Premium), “Cumplidor” (100), “Necesidad” (50), **“Hecho y derecho”** (40), “Buen pagador” (80), “Rey del trueque” (70), “Merezco un Oscar” (100), “Justiciero” (90), “Justicia por mano propia” (60), “Moderador en prueba” (80), “Árbitro justo” (150), “Milloneta” (solo insignia), “Cero strikes” (insignia + 100), “Excusa verificada” (80).
- **Sello “Hecho y Derecho”**: trato completado + verificado (escrow + verificación + pago justo); visible en perfil/trato/landing.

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
- **Telemetría en disputas:** moderador ve solo el caso asignado (30 días, sin chats/datos personales, `moderation_log`); usuario normal puede pedir permiso opt-in para ver **resumen agregado** de 30 días; **si rechaza no se escanea ni penaliza**; escaneo solo con caso asignado (disputa, reporte verificado, justificación 🟠, orden de fundador con registro).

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
| **Lix / Optix** | — | Protocolo `lix://` y navegador `ox://` (futuro) |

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
2. **Fase 2:** tratos con escrow + verificación automática + cancelación/compensación + reputación básica + Cloudflare Worker (403 + API Rest).
3. **Fase 3:** grupos privados + vínculos (Familia/Trabajo/Unión) + tutor + telemetría de justificación.
4. **Fase 4:** descubrimiento + reclutadores + tarjetas complejas + gobernanza + Lix/Optix.

**Proyecto paralelo:** **Asere** (revista estudiantil Android; `MainIniActivity.java` 1,335 líneas con `ListRecycleAdapter.getView()` 900 líneas — media, reacciones, comentarios paginados, TTS, PostCache offline 48h; splash con 3 videos FlipaClip `a`/`p`/`qbl`).

---

## 13. Reglas de oro

1. `access.xml` = gating UX; seguridad real = **Firebase Security Rules + App Check** (+ Worker en edge).
2. Repos públicos + token read-only fine-grained rotativo = riesgo nulo real; `firebase.json` público por diseño.
3. Solo `gemacorp.github.io/<nombre>` y `/forms/<nombre>` en v1; sin self-hosted.
4. Las Gemas **no se compran ni canjean por dinero real/cripto fuera de JFiles**; solo recursos/servicios internos.
5. Todo trato de valor va con **escrow**; verificación automática en datos; selecciones verificables; confirmación humana.
6. Compensación automática al dev si el negocio cancela con avance verificado (techo 60%); cancelación honesta solo antes de empezar.
7. Justicia con telemetría + ventana 48h + ✅/🟠/🔴; **solo el Worker pone 🔴**.
8. Moderación participativa con Gemas auditables; voto por reputación, no por Gemas; reglas de seguridad no se votan.
9. Privacidad por defecto (opt-in), sin datos sensibles, tutor opcional, seguridad de menores.
10. MVP primero; calidad sobre cantidad (tests, módulos <300 líneas, Git atómico, doc), constancia sin quemarse.

---

## 14. Cómo contribuir (interno)

- Repositorio **privado** de Gema Corp; acceso solo a miembros autorizados.
- Issues/PRs con descripción clara y pruebas (tests o verificación manual documentada).
- No exponer tokens con escritura; no poner secretos en `pages/`; no saltar el escrow/verificación.
- Documentación en `docs/` (arquitectura, access.xml, fj, jforms, excel, worker, api, gema-state, tratos, justicia, moderación, gobernanza, vínculos, planes, roadmap, marca, faq, glosario, changelog).

---

## 15. Licencia propietaria

```text
Copyright (c) 2026 Gema Corp (George + Maikel). Todos los derechos reservados.

LICENCIA PROPIETARIA — GEMA CORP

Este software, su código fuente, documentación, diseños, marcas, logotipos,
iconos, arquitectura, protocolos (.fj, access.xml, api declarativa, lix://,
ox://), economía (Gemas, Gema State), textos y demás materiales asociados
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
      "WorkSpace", "Gema State", "Gemas", "Mage", "Hecho y Derecho",
      "Lix", "Optix" sin autorización expresa;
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

**Gema Corp — George + Maikel. Hecho en Cuba, con corriente intermitente y sin tarjeta.**
