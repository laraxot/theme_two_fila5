# Two — tema frontend TechPlanner

Tema frontend Two dell’ecosistema Laraxot, nato nel monorepo TechPlanner (`laravel/Themes/Two`): viste Blade, Tailwind CSS 4, Vite e componenti Filament 5.

## Perché esiste

È il volto pubblico delle applicazioni TechPlanner: separare il tema dal modulo di dominio permette di riusarlo e farlo evolvere senza toccare la logica di pianificazione.

## Cosa fa

- Viste Blade e risorse frontend in `resources/`, asset in `public/`.
- Build con Vite e Tailwind (`vite.config.js`, `tailwind.config.js`).
- Componenti Filament 5 dichiarati in `composer.json` (tables, schemas, forms, infolists, actions, notifications, widgets, support).
- Test e Testbench presenti (`tests/`, `testbench.yaml`).

## Confini — cosa non fa

- Non contiene logica di dominio TechPlanner: quella vive in `module_techplanner_fila5`.
- Non è il tema civico PA: per Design Comuni/AGID vedere Sixteen.
- Contenuti e branding sono dell’applicazione ospite.

## Stack e requisiti

- PHP ^8.3, Laravel con Filament ^5.
- Node per la build Vite/Tailwind.
- `composer.json`: `laraxot/theme-two`, licenza dichiarata `proprietary` ma file `LICENSE` presente: da allineare e verificare.

## Installazione e uso

Nel monorepo TechPlanner il tema è già in `laravel/Themes/Two`; questo repository ne è la copia dedicata. Si monta come tema dell’app ospite e si compilano gli asset con Vite.

## Documentazione

Documentazione in `docs/`; changelog in `CHANGELOG.md`.

## Sviluppo

- Branch di lavoro: `dev`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

Nessuna licenza dichiarata in root: da verificare prima di riuso o redistribuzione.
