# FreeSynergy Documentation System

Authoring standard for the documentation. Durable rules and decisions live in
[`CONVENTIONS.md`](CONVENTIONS.md) and [`product-decisions.md`](product-decisions.md). This file describes the concrete
file sets and layout agents must follow when writing docs.

## 📚 Project Structure and Conventions

### Directory Structure

```
fs-documentation/
├── docs/                    # NUR veroeffentlichte Doku (mkdocs -> site/)
│   ├── en/                 # Englisch (ERSTE Sprache, ADR 0008)
│   │   ├── components/     # Bauebene: primitives/ widgets/ workbenches/
│   │   ├── programs/       # Laufebene: apps/ suites/ platform/  (frontends/<programm>/<version>/, ADR 0012)
│   │   ├── interactions/   # gestures/ + animations/  (Querschnitt)
│   │   └── data/           # standardisierte Daten (standards, mappings, formate, modelle, felder, konventionen, api)
│   └── de/                 # Deutsch (zweite Sprache, wird mitgezogen)
├── conventions/            # Regeln + Gedaechtnis (CONVENTIONS.md, product-decisions.md, doku-standard.md)
├── todo/                   # Aufgaben je Modell (qwen / translator / opus)
├── temp/                   # unsortiert
├── scripts/                # Generatoren/Pruefer (Schattenbaum)
├── .github/  ·  mkdocs.yml  ·  requirements.txt  ·  LICENSE
```

Nur `docs/` wird gebaut. Alles andere ist Repo-Unterstuetzung und erscheint nicht auf der Site.

### Language Requirements

- **Primary language**: English (`en/`) — ADR 0008
- All documentation is created in **English first**; German (`de/`) is maintained in parallel
  and kept as close to `en/` as possible
- Further languages (`fr/`, …) are added as needed
- **Never link across languages**: in `en/` every cross-reference points to the
  same language tree (`en → en`), never to `de/` – even when the target file
  does not exist there yet, because the translation will follow. Language
  switching happens only through the switcher in the `index.md` files
- New languages can be added by creating subdirectories (e.g., `es/`, `it/`, etc.)

### Documentation Generation

- Built with **MkDocs** + **Material Theme**
- Live documentation: https://freesynergy.github.io/fs-documentation/

---

## 🗂️ Category Structure

All program documentation lives under `docs/[language]/programs/`, grouped by **level**
(see ADR 0001), each category holding `frontends/<program>/<version>/` (file set ADR 0012) and `requirements.md`.

### Levels and categories

```
docs/[language]/programs/
├── apps/       # Ebene 4 – calendar, contact, gallery, helpdesk, maps, marketing,
│               #   messenger, projectmanagement, streaming, whiteboards, wiki
├── suites/     # Ebene 5 – crm, democracy, erp, marketplace, workflows
└── platform/   # Ebene 6 – desktop, crates

Jede Kategorie enthält `frontends/<programm>/<version>/` (ADR 0012) und `requirements.md`
(Pflichtmenge + Kür, ADR 0006).
```

Neue Kategorie der passenden Ebene zuordnen; Level-Grenze = „laeuft es allein?“.

### Folder Naming Conventions

- **Lowercase** with **German names** (e.g., `messenger`, `wiki`, `helpdesk`)
- **No spaces** - use hyphens or camelCase if needed
- **Consistent** across all language directories

### File Naming Conventions

File set per frontend: see **Frontend file set (ADR 0012)** below and `conventions/templates/frontend/`.

### Non-Program Documentation Areas

Areas outside `apps/` use their own, smaller file sets:

| Area | Location | Files per entry |
|------|----------|-----------------|
| UI components | `docs/de/components/<band>/<category>/<component>/` | `description.md`, `appearance.md`, `attributes.md`, `usage.md` (all four required; `examples.md` was merged into `usage.md`) |
| Gestures | `docs/de/gestures/<category>/<gesture>/` | `description.md`, `attributes.md`, `appearance.md` |
| Animations | `docs/de/animations/<category>/<animation>/` | `description.md`, `attributes.md`, `appearance.md` |
| Standardized data | `docs/de/data/` + `docs/de/data/<domain>/<standard>/` | Cross-cutting: `index.md`, `standards.md`, `mappings.md`, `formats.md`, `models.md`, `fields.md`, `conventions.md`, `api.md`. Per standard: `index.md` (domain), `description.md`, `storage.md` (+ optional `beispiele.md`, `mapping.md`) |

Every area has an `index.md` that lists all entries in a table and documents the shared attributes/configuration.

---

## 📋 Every Category with Examples

### 1. Wiki (Wiki-Systeme)

**Description**: Knowledge management and documentation platforms

**Programs**:
- **wikijs** - Modern, lightweight wiki with markdown support
- **xwiki** - Enterprise wiki with extensions and macros
- **mediawiki** - Wikipedia'swiki engine
- **tango.io** - Modern team knowledge base
- **notion** - All-in-one workspace (wiki features)
- **confluence** - Atlassian team collaboration
- **vscodium** - VS Code without telemetry (for local wiki hosting)
- **dokuwiki** - Simple file-based wiki
- **mediagoblin** - Federated media hosting platform
- **twiki** - Enterprise wiki with Perl backend
- **mdwiki** - Markdown-based wiki
- **wiki.md** - Simple markdown wiki
- **gollum** - GitHub-style wiki
- **bookstack** - Book-based documentation system
- **wiki.js** - Modern, powerful wiki platform

**What fits**: Any system for creating, editing, and organizing knowledge base articles, documentation, or collaborative writing.

---

### 2. Messenger (Instant Messaging)

**Description**: Communication and collaboration platforms

**Programs**:
- **outlook** - Microsoft email and collaboration
- **kontact** - KDE's personal information manager
- **thunderbird** - Mozilla email client
- **element** - Matrix-based secure messaging
- **discord** - Voice, video, and text chat
- **mastodon** - Decentralized social network
- **telegram** - Cloud-based messenger with bots
- **signal** - Private messaging with E2E encryption
- **whatsapp-web** - WhatsApp web interface
- **jabber/xmpp** - Open instant messaging protocol
- **skype** - Microsoft communication platform
- **rocketchat** - Open source team chat
- **mattermost** - Open source Slack alternative
- **irc** - Internet Relay Chat clients
- **wire** - Secure messaging platform

**What fits**: Any system for real-time communication, chat, email, or social networking.

---

---

### 3. Marketing (Marketing & Analytics)

**Description**: Marketing automation, CRM, and analytics tools

**Programs**:
- **mailchimp** - Email marketing platform
- **hubspot** - All-in-one CRM and marketing software
- **salesforce** - Customer relationship management
- **intercom** - Customer messaging platform
- **convertkit** - Email marketing for creators
- **mailgun** - Email delivery service
- **stripe** - Payment processing (marketing integrations)
- **google-analytics** - Web analytics service
- **hotjar** - User behavior analytics
- **mixpanel** - Product analytics
- **campaign-monitor** - Email marketing service
- **activecampaign** - marketing automation
- **klaviyo** - Email marketing for growing businesses
- **sendgrid** - Email delivery service
- **campaign-forgot** - Email campaign management

**What fits**: Any tool for email marketing, customer relationship management, analytics, or marketing automation.

---

### 4. Whiteboards (Whiteboard-Systeme)

**Description**: Collaborative digital whiteboards for brainstorming and planning

**Programs**:
- **mural** - Visual collaboration platform
- **miro** - Online whiteboard for team collaboration
- **excalidraw** - Collaborative whiteboard
- **figma** - Interface design tool with whiteboard features
- **jamboard** - Google's digital whiteboard
- **leantime** - Open source project management with whiteboard
- **stormboard** - Collaborative brainstorming tool
- **whimsical** - Visual collaboration for teams
- **gitmind** - Mind mapping tool
- **mindmeister** - Online mind mapping

**What fits**: Any collaborative whiteboard, mind mapping, or visual brainstorming tool.

---

### 5. Helpdesk (Help Desk & Support)

**Description**: Customer support and ticket management systems

**Programs**:
- **osTicket** - Open source help desk system
- **rt** - Request Tracker for ticket management
- **zammad** - Open source help desk
- **freshdesk** - Customer support software
- **zendesk** - Customer service platform
- **helpscout** - Customer support tool
- **civicrm** - Constituent relationship management
- ** GLPI** - IT asset management
- **sysaid** - IT service management
- **servertime** - Help desk software
- **kayako** - Customer support platform

**What fits**: Any help desk, ticketing system, or customer support management tool.

---

### 6. Project Management (Projektmanagement)

**Description**: Tools for managing projects, tasks, and teams

**Programs**:
- **trello** - Kanban-style project management
- **asana** - Work management platform
- **jira** - Issue and project tracking (Atlassian)
- **redmine** - Flexible project management web app
- **taiga** - Agile project management
- **monday.com** - Work operating system
- **clickup** - Productivity platform
- **linear** - Issue tracking and project management
- **nocalhost** - Cloud development platform
- **plantronics** - Audio and collaboration
- **toggl** - Time tracking
- **notion** - All-in-one workspace (project features)
- **coda** - Doc-based project management
- **smartsheet** - Work management and collaboration
- **wrike** - Project management software

**What fits**: Any project management, task tracking, or work collaboration tool.

---

### 7. Contact/CRM (Kontakt/CRM)

**Description**: Customer relationship management and contact management

**Programs**:
- **civicrm** - Constituent relationship management
- **suitecrm** - Open source CRM
- **odoo** - Business management software (CRM module)
- **frappe** - Modern ERP with CRM
- **metronic** - CRM system
- **pipedrive** - Sales pipeline management
- **lessonly** - Customer data platform
- **salesforce** - CRM platform
- **hubspot** - CRM platform
- **zoho-crm** - CRM software
- **insightly** - CRM and project management
- **pabbly-crm** - CRM software
- **capsule** - CRM for small businesses
- **sugarcrm** - CRM platform
- **roistat** - Marketing analytics and CRM

**What fits**: Any CRM, contact management, or customer relationship tool.

---

### 8. Calendar (Kalender)

**Description**: Calendar and scheduling systems

**Programs**:
- **google-calendar** - Google's calendar service
- **outlook-calendar** - Microsoft calendar
- **ical** - iCalendar format support
- **davical** - CalDAV server
- **nextcloud-calendar** - Calendar app for Nextcloud
- **kolab** - Groupware with calendar
- **caldav** - Calendar access protocol
- **sabredav** - CalDAV and CardDAV server
- **memacs** - Calendar data extraction
- **planner** - Task and calendar management
- **taskwarrior** - Task management with calendar
- **org-mode** - Emacs organization mode
- **todoist** - Task management with calendar
- **toodledo** - Task and time management
- **clockwork** - Calendar synchronization

**What fits**: Any calendar, scheduling, or time management system.

---

### 9. Desktop (Desktop-Applikationen)

**Description**: Desktop applications and software

**Programs with frontend documentation** (`programs/platform/desktop/frontends/<program>/`):
- **homarr** - Homelab dashboard with widgets and Docker integration
- **heimdall** - Personal dashboard with server statistics (Laravel)
- **homer** - Static dashboard, YAML configuration only
- **dashy** - Highly configurable dashboard (Vue) with auth and widgets
- **homepage** - Static service dashboard with live widgets
- **gethomepage** - Service client library behind homepage
- **launchboard** - Commercial no-code homelab dashboard
- **synology-dsm** - Commercial NAS desktop portal (`SYNO.*` REST API)

**Programs**:
- **libreoffice** - Office suite
- **firefox** - Web browser
- **chrome** - Google Chrome
- **thunderbird** - Email client
- **krita** - Digital painting
- **gimp** - Image editor
- **inkscape** - Vector graphics editor
- **blender** - 3D creation suite
- **obs-studio** - Video recording and streaming
- **audacity** - Audio editor
- **shotcut** - Video editor
- **kdenlive** - Video editor
- **vlc** - Media player
- **mpv** - Media player
- **telegram-desktop** - Desktop messenger
- **element-desktop** - Desktop messaging
- **discord** - Desktop app
- **slack** - Desktop app
- **zoom** - Video conferencing
- **skype** - Communication platform

**What fits**: Any desktop application or software for productivity, creativity, or communication.

---

### 10. CRM (Customer Relationship Management)

**Description**: Customer relationship management systems

**Programs**:
- **civicrm** - Constituent relationship management
- **suitecrm** - Open source CRM
- **odoo** - Business management software
- **frappe** - Modern ERP with CRM
- **metronic** - CRM system
- **pipedrive** - Sales pipeline management
- **lessonly** - Customer data platform
- **salesforce** - CRM platform
- **hubspot** - CRM platform
- **zoho-crm** - CRM software
- **insightly** - CRM and project management
- **pabbly-crm** - CRM software
- **capsule** - CRM for small businesses
- **sugarcrm** - CRM platform
- **roistat** - Marketing analytics and CRM

**What fits**: Any CRM, contact management, or customer relationship tool.

---

### 11. Democracy (Demokratie-Systeme)

**Description**: Democratic decision-making and participation platforms

**Programs**:
- **liquid-feedback** - Participatory decision-making
- **democracy-app** - Digital democracy platform
- **polis** - Large-scale deliberation platform
- **circo** - Citizen participation platform
- **democracy-workflow** - Democratic workflows
- **polideo** - Video platform for democracy
- **decidim** - Participatory democracy platform
- **popular** - Citizen participation
- **consul** - Open source participatory platform
- **democracy-enabler** - Democracy tools

**What fits**: Any platform for democratic decision-making, voting, or citizen participation.

---

### 12. Maps (Kartensysteme)

**Description**: Mapping and GIS systems

**Programs**:
- **openstreetmap** - Collaborative map project
- **mapbox** - Customizable maps
- **leaflet** - Interactive maps library
- **cesium** - 3D globe and map engine
- **qgis** - GIS software
- **arcgis** - Geographic information system
- **google-maps** - Google Maps API
- **openlayers** - Maps library
- **carto** - Geospatial platform
- **maplibre** - Open source mapping
- **tangram** - Real-time 3D maps
- **mapnik** - Map rendering engine
- **geoserver** - Geospatial server
- **postgis** - Spatial database
- **mapbox-gl-js** - Interactive maps

**What fits**: Any mapping, GIS, or geospatial system.

---

### 13. ERP (Enterprise Resource Planning)

**Description**: Enterprise resource planning systems

**Programs**:
- **odoo** - All-in-one business software
- **frappe** - Modern ERP
- **sage** - Accounting and business management
- **SAP** - Enterprise software
- **oracle-erp** - Oracle ERP
- **infor-erp** - Infor ERP
- **microsoft-dynamics** - Business management solutions
- **netSuite** - Cloud ERP
- **acumatica** - Cloud ERP
- **iqz** - ERP system
- **axelor** - Open source ERP
- **erpnext** - Free and open source ERP
- **tryton** - Enterprise management system
- **ofbiz** - Apache OFBiz
- **dolibarr** - ERP/CRM for small businesses

**What fits**: Any ERP system for business management, finance, or operations.

---

### 14. Workflows (Workflow-Automatisierung)

**Description**: Workflow automation and integration platforms

**Programs**:
- **n8n** - Workflow automation tool
- **make** -formerly Integromat
- **zapier** - Automation platform
- **automate** - Workflow automation
- **node-red** - Flow-based programming
- **apache-airflow** - Workflow management
- **apache-airflow-composer** - Managed Airflow
- **luigi** - Workflow management
- **dagster** - Data orchestrator
- **prefect** - Workflow orchestration
- **kestra** - Modern workflow engine
- **temporal** - Workflow orchestration
- **caddy** - Web server with automation
- **traefik** - Reverse proxy
- **nifi** - Dataflow automation

**What fits**: Any workflow automation, integration, or orchestration platform.

---

## 📁 Frontend file set (ADR 0012)

Superseded the old "6-File-Per-Program" structure (2026-11-05). The binding rules:

- **File set and paths:** ADR 0012 (frontends with versions, in git history)
  (`programs/<level>/<category>/frontends/<program>/<version>/`, required vs. if-needed files,
  `themes/`, suites with `shared/` and `apps.md`).
- **Templates to copy:** `conventions/templates/frontend/` and `conventions/templates/suite/`.
- **Selection and wording:** ADR 0013 — functions are described in our own words, nothing is
  copied; every program index states its *Notable ideas*; research is stored with source and date.
- **Generated parts:** `python3 scripts/gen_frontend_indexes.py` writes `frontends/index.md`,
  the `## Documented versions` block of every program `index.md`, the frontends block in the
  category `index.md`, and a `requirements.md` skeleton if missing. Hand-written text outside the
  `<!-- gen:… -->` markers is kept. `--extract-themes` moves colour/typography sections from
  `layout.md` into `themes/`.

---

## 🧩 UI Components (`docs/de/components/<band>/<category>/<component>/`)

Three bands (= levels, ADR 0001/0004): `primitives/`, `widgets/`, `workbenches/`. Inside each
band the ten type categories keep their meaning, each with its own `index.md`; every component
lives in a directory of its own. The binding component → band is `conventions/CONVENTIONS.md` §3:

| Category | Contains | Example components |
|----------|----------|--------------------|
| `basics/` | base class and the smallest building blocks | `base.md`, `label`, `separator`, `link`, `kbd` |
| `actions/` | single actions and groups of actions | `button`, `button-group`, `floating-action-button` |
| `navigation/` | menus, bars, path navigation, command palette | `menu`, `tabs`, `breadcrumb`, `command` |
| `containers/` | boxes and layout surfaces | `card`, `panel`, `accordion`, `split-view`, `wizard`, `scroll-area` |
| `overlays/` | surfaces with their own focus lifetime | `modal`, `drawer`, `popover`, `tooltip`, `context-menu`, `alert-dialog`, `hover-card` |
| `feedback/` | state made visible | `alert`, `toast`, `progress`, `spinner`, `skeleton`, `badge`, `empty-state` |
| `fields/` | entering and choosing values | `field`, `text-input`, `select`, `combobox`, `date-picker`, `otp-input` |
| `data/` | presenting data | `table`, `list-view`, `tree-view`, `timeline`, `chart`, `description-list` |
| `media/` | playing and showing media | `media-player` (parent of `audio`/`video`), `image`, `icon`, `carousel` |
| `special/` | composites with their own data model | `embed`, `code-editor`, `whiteboard`, `map-view`, `dashboard` |

**Inheritance model.** `basics/base.md` is the parent class: it defines the inherited
attributes (`id`, `label`, `visible`, `enabled`, `size`, `theme`, `rounded`, `variant`,
`state`, `tabIndex`, `onClick`/`onFocus`/`onBlur`, `gesture`, `animation`, ARIA), the size
scale, the state names, the fixed section order and the naming convention
(`-input`, `-picker`, `-editor`, `-view`, `-menu`/`-bar`). A component's `attributes.md`
lists **only its own** attributes and ends with the section `Geerbt von` pointing at the
base class. Real inheritance is expressed in the `Erbt von` row of the profile table
(e.g. `audio` → `media-player`, `context-menu` → `menu`).

**File set per component** (fixed order of sections):

| File | Sections |
|------|----------|
| `description.md` | profile table → Beschreibung → Verwendungszweck → Varianten → Features → Abgrenzung → Best Practices → Siehe auch |
| `appearance.md` | Grundlayout → Varianten → Größen → Farben und Zustände → Hover- und Fokus-Effekte → Reaktiv |
| `attributes.md` | Hauptattribute → Verhalten → Darstellung → Events → Barrierefreiheit → (component specific) → Geerbt von |
| `usage.md` | Anwendung → Beispiele → Szenarien (the former `examples.md` is merged here) |

**Profile table (Steckbrief).** `description.md` starts with a Markdown table (no YAML
frontmatter, deliberately) carrying `Kategorie`, `Erbt von`, `Varianten`, `Zustände`,
`Gesten`, `Animationen`, `Verwandt`, `Rolle`, `Status`. It makes the cross references to
`gestures/` and `animations/` machine readable and is the input for the generators.

**Tools** (stdlib only, each supports a dry run without `--apply`):

| Tool | Purpose |
|------|---------|
| `scripts/gen_component_indexes.py` | `--lang en` (default) / `de`: writes `docs/<lang>/components/index.md` and the band and category `index.md` files from the directory tree and profile tables (English texts for `en`, German for `de`); writes the `mkdocs.yml` nav block (between `# BEGIN/END components nav`) for both `en/` and `de/` trees; checks the component → band assignment; `--check` fails on drift |
| `scripts/check_components.py` | `--lang en` (default) / `de`: validates the standard of that tree: band assignment, required files, profile fields, required sections, table cell counts, dead links, base-class attributes, near-duplicates, pages missing from the nav |
| `scripts/migrate_links.py` | rewrites relative **and** absolute markdown links after a directory move given as `OLD=NEW`; run before `git mv`; `--dry-run`/`--check` |
| `scripts/fix_links.py` | re-resolves every internal link against a name registry built from `docs/`; run after `git mv` with `--force` — no depth arithmetic needed; `--dry-run`/`--check` |
| `scripts/gen_frontend_indexes.py` | builds `frontends/index.md` per category, the versions block per program, the frontends block in the category index, `requirements.md` skeletons (ADR 0012); `--check` for CI |
| `scripts/gen_usage_pages.py` | creates missing `usage.md` from description + attribute tables |
| `scripts/add_steckbrief.py` | inserts/refreshes the profile table and the `Siehe auch` section |
| `scripts/standardize_sections.py` | renames/merges/reorders section headings, repairs `Default` column |

CI runs `check_components.py` and `gen_component_indexes.py --check` (each with `--lang en` and `--lang de`) before the site build,
so numbers and navigation cannot drift again.

Relative links inside a component directory use **four** levels for areas outside
`components/` (`../../../../interactions/gestures/`), three levels for a component in
another band (`../../../primitives/basics/base.md`) and one or two levels inside the
same band (`../text-input/`, `../index.md`). After any move that changes directory
depth, run `scripts/fix_links.py --force` — it re-anchors every link by name, so the
depth arithmetic never has to be done by hand.

## 🖱️ Interaction Areas (Gestures and Animations)

### Gestures (`docs/de/gestures/<category>/<gesture>/`)

Six family directories, each with its own `index.md`, each gesture in a directory of its own:

| Category | Gestures |
|----------|----------|
| `tap/` (Tipp-Gesten) | tap, double-tap, long-press, force-press, multi-finger-tap, multi-finger-long-press (6) |
| `swipe/` (Wisch-Gesten) | swipe, flick, drag, edge-swipe, multi-finger-swipe, draw-gesture (6) |
| `transform/` (Transformations-Gesten) | pinch, spread, rotate (3) |
| `special/` (Spezielle Gesten) | hover, fingerprint (2) |
| `device/` (Geräte-Gesten) | shake, tilt, flip, wave (4) |
| `combined/` (Kombinations-Gesten) | pull-to-refresh, drag-and-drop (2) |

Total: **23 gestures**, three files each (`description.md`, `attributes.md`, `appearance.md`).

Within a family the gestures mirror each other (tap/double-tap, pinch/spread, swipe/flick/edge-swipe); the families answer **how the gesture moves**, never how many fingers do it. Finger count is not part of a gesture's identity: in `transform/` and in the multi-finger variants the number of fingers is a **configuration value** (`pointerCount`) — spreading with five fingers or rotating with three are the same gestures, so an extra finger count never adds a new gesture; only new behaviour (direction, action, sensor) does.

Pointer counts are a **device limit**, not a gesture identity: a touch sensor reports every simultaneous contact (typically 5–10). The base gestures of `tap/`, `swipe/` and `combined/` are therefore **multipoint-capable** (recognised on the primary pointer or the centroid of all pointers) — “one finger” is the minimum, not the maximum. `transform/` gestures and the multi-finger variants never run single-point (distance/angle need at least two pointers). The three exceptions without multipoint are `draw-gesture` (one path = one stroke; more fingers draw separate paths), `hover` (no contact, one hovering pointer) and `fingerprint` (the sensor reads exactly one finger pad). `device/` gestures have no pointers at all. Relative links inside a gesture directory use two levels: `../../index.md` for the gesture overview, `../../<category>/<gesture>/description.md` for a gesture in another family, `../../../animations/…` for areas outside `gestures/`.

Shared attributes: per-gesture callbacks (`onTap` … `onDrop`), thresholds (`tapThreshold`, `longPressThreshold`, `swipeThreshold`, `velocityThreshold`, `edgeSize`, `pointerCount`, `shakeThreshold`, `deadZone`, `matchThreshold`), `enabled`, plus `alternativeAction` for every gesture (WCAG 2.5.1 pointer gestures, 2.5.4 motion actuation, 2.5.7 dragging movements).

### Animations (`docs/de/animations/<category>/<animation>/`)

Eight category directories, each with its own `index.md`, each animation in a directory of its own:

| Category | Animations |
|----------|-----------|
| `entrance/` | fade-in, slide-in, zoom-in, scale-in, bounce-in, pop-in, expand, unfold (8) |
| `exit/` | fade-out, slide-out, zoom-out, scale-out, bounce-out, pop-out, collapse (7) |
| `feedback/` | shake, wiggle, ripple, press, lift, tick-draw, highlight, elastic, rubber-band (9) |
| `loop/` | spin, pulse, heartbeat, glow (4) |
| `loading/` | progress, skeleton, typing, dots (4) |
| `transition/` | flip, rotate, morph, cross-fade, cross-slide, reorder (6) |
| `movement/` | parallax (1) |
| `organization/` | stagger, cascade (2) |

Total: **41 animations**, three files each (`description.md`, `attributes.md`, `appearance.md`).

Within the categories, entrance and exit are **families** (mirrored pairs): `fade-in`/`fade-out`, `slide-in`/`slide-out`, `zoom-in`/`zoom-out`, `scale-in`/`scale-out`, `bounce-in`/`bounce-out`, `pop-in`/`pop-out`, `collapse`/`expand`, `rotate`/`spin`, `pulse`/`heartbeat` are documented separately but described as one family driven by `direction` — the 41 documents could collapse to 32 family documents. `animations/index.md` keeps the category table, the tree, the family table and a prioritised list of candidate additions (not yet created).

Relative links inside an animation directory therefore use two levels: `../../index.md` for the animation overview, `../../<category>/<animation>/description.md` for an animation in another category, `../../../components/…` for areas outside `animations/`.

Shared attributes: `animation`, `duration`, `timingFunction`, `delay`, `iterationCount`, `direction`, `fillMode`, `playState`, plus `respectReducedMotion`.

Note: `gestures/shake` (input: user shakes the device) and `animations/shake` (output: element wobbles as feedback) are deliberately separate documents.

## 📦 Standardized Data (`docs/de/data/`)

| File | Content |
|------|---------|
| `index.md` | Overview, models table, data types, basic rules |
| `standards.md` | Which existing external standard covers which data area; each entry carries a verification status (✅ verified at RFC Editor / w3.org / schema.org, ⚠️ unverified, ❌ proven absent) |
| `mappings.md` | Our fields ↔ standard fields (JSContact RFC 9553, JSCalendar RFC 8984, vCard RFC 6350, ActivityStreams 2.0, schema.org); naming conflicts and open gaps |
| `formats.md` | JSON, NDJSON, YAML, TOML, CSV/TSV, XML, MessagePack, Parquet, Markdown frontmatter, ICS, VCF, GeoJSON, JSON Schema |
| `models.md` | User, Team, Message, Document, Block, Event, Task, Contact, Location, File, Tag, Comment, Notification, Revision, Integration |
| `fields.md` | ID, time, naming, communication, enums, permissions, metadata fields; null rules |
| `conventions.md` | Naming, file sets, versioning, JSON Schema pattern, validation, i18n, accessibility data |
| `api.md` | Shared CRUD pattern, response envelope, pagination, filters, error format, sync, webhooks, SDKs |

Program `api.md` files document program-specific deviations from this pattern.

## 🔗 Cross-Linking Requirements

### Within a Program's Documentation

All 6 files should include cross-links to each other:

**In `menu.md`**:
- Link to features, description, structure, shortcuts, and api

**In `features.md`**:
- Link to menu, description, structure, shortcuts, and api

**In `description.md`**:
- Link to menu, features, structure, shortcuts, and api

**In `structure.md`**:
- Link to menu, features, description, shortcuts, and api

**In `shortcuts.md`**:
- Link to menu, features, description, structure, and api

**In `api.md`**:
- Link to all other files in the program's documentation

### Between Categories

- Link related programs across categories
- Link to related documentation in other languages
- Link to main documentation index

### Between Languages

- Each language directory should mirror the structure of others
- Cross-link between language versions where applicable

---

## 📝 Content Requirements by File Type

| Requirement | menu.md | features.md | description.md | structure.md | shortcuts.md | api.md |
|-------------|---------|-------------|----------------|--------------|--------------|--------|
| German language | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cross-links | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Examples | Optional | Optional | Optional | Optional | ✅ | ✅ |
| Code snippets | Optional | Optional | Optional | Optional | Optional | ✅ |
| ASCII diagrams | Optional | Optional | Optional | ✅ | Optional | Optional |
| Tables | ✅ | ✅ | Optional | ✅ | ✅ | ✅ |
| Comparison tables | Optional | Optional | ✅ | Optional | Optional | Optional |

---

## 🚀 Adding a New Program

### Step-by-Step Process

1. **Determine the correct category** for the program

2. **Check first** that the program has a notable idea or is widely learned (ADR 0013).

3. **Copy the template** `conventions/templates/frontend/_program/` to
   `docs/en/programs/[level]/[category]/frontends/[program-name]/`, rename `_version/` to the
   vendor's current version, fill in the required files (only `docs/en/`, ADR 0011).

4. **Store sources** with URL and date in the program `index.md` (ADR 0013).

5. **Run** `python3 scripts/gen_frontend_indexes.py` — it updates the category lists and the
   versions block.

6. **Add the capabilities** to the category `requirements.md`.

7. **Translation folders** of a program are named `locales/` (`de.mf2`, `en.mf2`), never `texts/` (clashes with the program fs-texts, ADR 0087 addendum 2026-11-16).

8. **Update the mkdocs.yml** navigation section if needed

9. **Test the documentation** locally with MkDocs

---

## 📚 Additional Notes

### Language Support

- English (`en/`) is the primary language (ADR 0008)
- German (`de/`) is maintained in parallel, kept as close to `en/` as possible
- French (`fr/`) and other languages can be added by creating new subdirectories

### Documentation Maintenance

- Keep documentation up to date
- Update documentation when the program updates
- Fix broken links
- Add missing information

### Quality Standards

- Write in clear, concise English first; mirror in German
- Include examples where helpful
- Use tables for comparison and organization
- Include cross-links for easy navigation
- Follow the 6-file structure consistently

---

## 📞 Support

For questions or issues with the documentation:
- Check existing documentation
- Review similar programs' documentation
- Contact the FreeSynergy team

---

**Last Updated**: 2026-10-31
**Version**: 1.0
