# Voyager AI

![Voyager AI. An indigo travel chart with waypoints along a plotted route.](docs/images/voyager-cover.svg)

Voyager AI is a Spanish-language trip planner that turns a destination, dates and travel preferences into a day-by-day itinerary. Gemini drafts the plan with weather context from Open-Meteo. The app turns the result into a timeline with activity costs, travel tips, a budget breakdown and optional walking directions.

Built as a three-person software engineering project at the University of Castilla-La Mancha. The complete application is available on [`Sprint3-extended`](https://github.com/Javi-LC/isi-VoyagerAI/tree/Sprint3-extended).

[Trip planning](#trip-planning) · [Architecture](#architecture) · [Run locally](#run-locally) · [Team and contributions](#team-and-contributions)

## Trip planning

**Start with preferences.** Enter an origin and destination, choose dates and a budget tier, then add interests and dietary requirements. City autocomplete ranks matches from a local catalog and falls back to Nominatim. Suggestions support keyboard navigation and the form accepts free text. The planner gives feedback while the request runs and displays errors in the app.

![The Spanish-language Voyager AI planner with Madrid and Porto selected, two travel dates and trip preferences.](docs/images/trip-planner.png)

**Review the trip day by day.** Each activity pairs a time and place with a description, a tip and an estimated cost. The itinerary also brings together alerts, a category budget chart and, with a Mapbox token, daily maps with numbered stops and walking routes when directions are available.

![Voyager AI itinerary view showing the Madrid-to-Porto trip, export controls and the first day of activities.](docs/images/itinerary.png)

*Screenshots from the running app. The Porto itinerary uses sample provider responses and was captured with Mapbox unconfigured.*

**Return to a plan or take it with you.** The history view reopens plans saved to the local deployment’s SQLite database. Calendar export downloads an `.ics` file. PDF export opens a print view, where the browser provides **Save as PDF**.

## Architecture

![The planning request moves from React and FastAPI through Open-Meteo, Gemini, and concurrent Nominatim lookups. FastAPI stores the plan in SQLite and returns it to React. The browser requests maps and walking directions from Mapbox.](docs/images/planning-flow.svg)

| Layer | Implementation |
| --- | --- |
| Browser | React 19, TypeScript and Vite, with Tailwind via CDN, Lucide icons, Recharts and Mapbox GL. The client handles form state, itinerary rendering and exports. |
| API | FastAPI on Python 3.12. Pydantic defines the planning request and response. HTTPX and the asynchronous Gemini SDK handle provider calls. |
| Storage | SQLAlchemy and SQLite store the serialized itinerary. Docker Compose mounts a named volume so saved trips survive container recreation. |

### How a plan is built

1. **Resolve the destination.** FastAPI geocodes the destination with Open-Meteo, then uses `asyncio.gather` for the weather and news branches. In this snapshot the news branch returns an empty list. Open-Meteo supplies forecast context when available, and Gemini supplies any news or event suggestions shown in the result.
2. **Generate structured output.** The backend sends trip preferences and available context to Gemini, with `gemini-2.5-flash` as the configured default. It requests JSON and validates the parsed response with Pydantic. The response fields drive the timeline, alerts and budget view.
3. **Locate the stops.** A second `asyncio.gather` runs Nominatim lookups across the generated activities. Unresolved stops can fall back to the destination coordinates, so a marker can represent the city rather than an exact venue. The browser uses Mapbox for the basemap and walking directions.
4. **Save and return.** The API persists the plan and returns it to React. A per-key async lock and a ten-minute, in-memory response cache coalesce repeat submissions carrying the same `X-Idempotency-Key` within a server process.

The [planner router](https://github.com/Javi-LC/isi-VoyagerAI/blob/Sprint3-extended/backend/app/routers/planner.py) is the orchestration entry point. The [frontend API client](https://github.com/Javi-LC/isi-VoyagerAI/blob/Sprint3-extended/frontend/src/lib/api.ts) uses the Vite `/api` proxy first and has local backend fallbacks. [Earlier architecture notes](https://github.com/Javi-LC/isi-VoyagerAI/blob/Sprint3-extended/docs/arquitectura.md) document the initial design.

## Run locally

Use Git, Docker with Compose, and an internet connection for dependencies and external services. Use your own Gemini API key to generate an itinerary.

```bash
git clone --branch Sprint3-extended https://github.com/Javi-LC/isi-VoyagerAI.git voyager-ai
cd voyager-ai
cp .env.example .env
```

In PowerShell, use `Copy-Item .env.example .env` for the copy step. Edit the new, untracked `.env` in the repository root.

| Variable | Local configuration |
| --- | --- |
| `GEMINI_API_KEY` | Required for itinerary generation. Set your own server-side key. |
| `GEMINI_MODEL` | Optional model override. The default is `gemini-2.5-flash`. |
| `VITE_MAPBOX_TOKEN` | Optional browser-facing **public** Mapbox token. Leave the value empty to run without maps. |
| `NEWSAPI_KEY` | Leave empty for this snapshot. The legacy NewsAPI helper is outside the active planning path. |

```bash
docker compose up -d --build
docker compose ps
```

| Local address | Use |
| --- | --- |
| [localhost:5173](http://localhost:5173) | Voyager AI |
| [localhost:8001/docs](http://localhost:8001/docs) | FastAPI’s interactive API documentation |
| [localhost:8001/api/v1/health](http://localhost:8001/api/v1/health) | Backend liveness endpoint |

The frontend waits until the backend reports healthy. The health endpoint returns static provider status fields, so a healthy container only confirms that the backend is responding. Use `docker compose logs -f` for startup diagnostics and `docker compose down` to stop the services. On a system with Bash, Make and curl, `make test` runs local smoke checks for the service endpoints and trip history.

## Team and contributions

Voyager AI was built by Javier López Cabrera, Rubén Calzado and Adrián Alameda over three sprints. The team used proofs of concept to test provider calls and rendering, and kept UI mockups alongside architecture notes in Sprint 2. Sprint 3 brought the redesigned UI and persistence together, then added startup checks and smoke tests for the integrated services. The final extension builds on that branch history.

| Branch | What it contains |
| --- | --- |
| `main` | Project overview and documentation images. |
| `dev` | Early FastAPI orchestration, React dashboard and provider and rendering proofs of concept. |
| `sprint2` | Provider experiments, architecture notes and UI mockups. |
| `sprint3` | The redesigned interface and the SQLite-backed service baseline. |
| `Sprint3-temp` | Frontend/backend integration, shared history, city suggestions and local operations tooling. |
| `Sprint3-extended` | Final integrated snapshot, including activity maps, budget visualization and calendar and print exports. |

### Javier López Cabrera · [Javi-LC](https://github.com/Javi-LC)

- **Initial full-stack baseline.** Introduced the initial FastAPI planner, typed request and response models, provider adapters and concurrent weather/news orchestration. Added the first React dashboard and provider and rendering proofs of concept. [Backend baseline](https://github.com/Javi-LC/isi-VoyagerAI/commit/a89a5eb) · [Frontend and proofs of concept](https://github.com/Javi-LC/isi-VoyagerAI/commit/fc123b3)
- **Planner integration and history.** Connected the redesigned frontend to the backend, added local city autocomplete and a history interface over the existing SQLite-backed service, and added request fallback and per-key idempotency. [Frontend integration](https://github.com/Javi-LC/isi-VoyagerAI/commit/6e17b95) · [Autocomplete, history and request handling](https://github.com/Javi-LC/isi-VoyagerAI/commit/4a96734)
- **Local operations.** Added the environment template and ignore rules, updated Docker Compose and the Vite proxy, and added Makefile commands for service startup, health and history smoke checks, logs and container status. [Environment template](https://github.com/Javi-LC/isi-VoyagerAI/commit/631b63a) · [Compose and Vite setup](https://github.com/Javi-LC/isi-VoyagerAI/commit/a1444f1) · [Smoke checks](https://github.com/Javi-LC/isi-VoyagerAI/commit/b8d803c) · [Status command](https://github.com/Javi-LC/isi-VoyagerAI/commit/557f68f)

The redesigned interface and maps were contributed by Rubén. Adrián established the SQLite baseline and contributed the calendar and print exports, budget visualization and news-related changes. [Interface redesign](https://github.com/Javi-LC/isi-VoyagerAI/commit/ad6779a) · [Maps](https://github.com/Javi-LC/isi-VoyagerAI/commit/2911334) · [SQLite baseline](https://github.com/Javi-LC/isi-VoyagerAI/commit/ac9c10b) · [Extended features](https://github.com/Javi-LC/isi-VoyagerAI/commit/d28ced8)

## Scope and limitations

- Treat itinerary details, costs, alerts and generated news as planning suggestions. Check time-sensitive information with the relevant venue, operator or local source.
- The Compose setup is for local development. History is shared across the deployment and the API has no authentication. The print export also needs output escaping before it can safely handle arbitrary generated text in a shared deployment.
- Activity geocoding is concurrent and uncapped, and autocomplete can fall back to the public Nominatim service. Review both uses before hosting the app. The public service limits request rates and prohibits autocomplete. [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/)
