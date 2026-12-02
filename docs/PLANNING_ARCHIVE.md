# AstroPulse planning archive

This file collects the pre-hackathon planning documents that were kept outside the repo, in the order they were written:

1. [NASA Space Apps 2026: Top 3 Concepts](#1-nasa-space-apps-2026-top-3-concepts) (early October 2026, the shortlist that led to AstroPulse)
2. [AstroPulse: Project Proposal](#2-astropulse-project-proposal) (an earlier version of `docs/AstroPulse Project Proposal.pdf`)
3. [AstroPulse: Code Specification v3](#3-astropulse-code-specification-v3-python--django) (October 29, 2026)

The text of 1 and 2 was converted from PDF; 3 is the original markdown with headings shifted down one level.
Also archived but not reproduced: a saved copy of a third-party Next.js "plant disease assistant" site
(Agroshield), mirrored with HTTrack on October 25, 2026 as a UI reference. It was not our code and was not kept.

---

## 1. NASA Space Apps 2026: Top 3 Concepts

*Benjamin Ekow Attabra. Draft built from the Sept 17 challenge summaries, to revise once NASA published the full statements on Oct 28.*

### 1.1 Astronaut Health Monitoring: "Flight Surgeon in a Box"

**Challenge:** Create Health Monitoring Software for Astronauts on Space Missions (intermediate).

**Why it fits:** This is sequential modeling on physiological time series, which is what SeqCredit was (GRU led LSTM and tree models). It also draws on EdgeTutor's on-device, low-RAM design and on ethical-AI work, since health data is sensitive.

**The core idea:** On a Mars mission, a message to ground control can take many minutes each way, so the crew cannot wait for a flight surgeon. We build a monitor that runs fully offline on tablet-class hardware and flags problems early.

**What it does**
- Ingests multivariate vitals (heart rate, sleep, activity, SpO2, temperature) and forecasts each metric.
- Detects anomalies and drift against each astronaut's own baseline, not a population average.
- Explains every alert in plain language and links it to a source.

**Architecture**
- Forecasting: GRU/LSTM, compared against a simple statistical baseline.
- Anomaly layer: forecast residuals plus change-point detection.
- Explainer: quantized small LLM with RAG over NASA human-research documents, reusing EdgeTutor's offline pipeline (micro-embedder, local vector store, under ~1 GB RAM).
- Traceability: each claim cites its source passage, reusing the Santana AI claim-to-source work.

**Going beyond the brief**
- A "communication blackout" mode that shows the system working with no link to Earth.
- Privacy by design: all data stays on the device.
- Honest uncertainty: the dashboard shows forecast confidence and says "not enough data" instead of guessing.

**48-hour plan**
- Day 1: data ingestion, baseline model, GRU, first dashboard.
- Day 2: RAG explainer, offline demo, pitch video, polish.

**Risks:** Public astronaut data is sparse, so we may need analog or simulated data. We must label it clearly and never claim clinical validity. Scope creep: cut the LLM explainer before cutting the forecasting.

**Demo moment:** Pull the network cable, inject a simulated fever and sleep disruption, and watch the system raise a sourced alert.

### 1.2 Dancing with the SARs: Radar Change Detection

**Challenge:** Dancing with the SARs (surface change from radar). Difficulty and exact deliverables were unconfirmed until Oct 28.

**Why it fits:** A telecom engineering background makes radar, signals and noise familiar ground. Few teams will have that depth, and it allows a strong local-impact story.

**The core idea:** SAR sees through cloud and darkness, so it can track ground changes that optical satellites miss. We build a pipeline that turns raw radar time series into clear, trustworthy change maps that non-experts can read.

**What it does**
- Pulls a SAR time series for an area of interest and detects where the surface changed.
- Classifies change type where possible (for example vegetation loss, land disturbance, coastal change, ground movement).
- Shows results on an interactive map with a time slider and plain-language summaries.

**Architecture**
- Preprocessing: calibration, speckle filtering, co-registration.
- Detection: amplitude and coherence change metrics, then an ML classifier (for example a small CNN or gradient-boosted model) on top.
- Interface: web map with a confidence layer showing where the detection is weak.

**Going beyond the brief**
- A Ghana case study, such as coastal erosion or mining-driven land change, validated against optical imagery.
- Uncertainty maps so users know when not to trust a detection.
- A lightweight offline report generator for field teams with poor connectivity.

**48-hour plan**
- Day 1: data access, preprocessing, a working change metric on one site.
- Day 2: classifier, map interface, case study, pitch.

**Risks:** SAR has a steep learning curve and heavy files. Pick one small area early and avoid scope creep. Without ground truth, validation relies on comparison with optical data.

**Demo moment:** A before-and-after slider over a real Ghanaian site, with the detected change lighting up.

### 1.3 Flame in Freefall: Fire Safety from Microgravity Combustion Data

**Challenge:** Flame in Freefall: AI-Powered Fire Safety Insights from Microgravity Combustion Data. The data-suggestion site listed only two datasets, so this is a small-data problem.

**Why it fits:** The YARA work was about modeling in data-constrained environments. Few teams will choose this one, so a polished entry would stand out.

**The core idea:** Fire behaves differently in microgravity: flames can be spherical, burn weakly, and extinguish unexpectedly. We build a small-data model that learns how flame behavior changes with conditions, then turn it into a practical advisor for spacecraft fire safety.

**What it does**
- Learns how flame spread, size, and extinction depend on oxygen level, airflow, and fuel type.
- Predicts outcomes for untested conditions, with uncertainty.
- Answers "what happens if" questions through a simple interface.

**Architecture**
- Surrogate model: Gaussian process or small ensemble that works well on few samples.
- Physics-informed constraints, so predictions stay consistent with known combustion behavior.
- Image/video feature extraction if the datasets include flame imagery.
- Advisor layer: a short LLM explanation grounded in the source experiments.

**Going beyond the brief**
- Active-learning suggestions: tell NASA which experiment conditions would reduce uncertainty most.
- A side-by-side Earth versus microgravity flame comparison.

**48-hour plan**
- Day 1: understand the data, baseline models, first uncertainty plots.
- Day 2: advisor interface, active-learning recommendations, pitch.

**Risks:** Very small data can limit what we can claim, so we must be careful about overfitting. Combustion is a new domain, so a mentor or domain reading list is needed early.

**Demo moment:** Change oxygen level on a slider and watch the predicted flame behavior and confidence band update.

*All details of challenge scope and datasets were provisional and to be checked against the official statements before committing.*

---

## 2. AstroPulse: Project Proposal

An offline health self-assessment tool for astronauts. Entry for "Create Health Monitoring Software for Astronauts on Space Missions" (Intermediate).

### Summary

AstroPulse runs entirely on one device with no network. An astronaut completes a short prompted check-in, and the tool compares each reading with that person's own recent baseline and with published safety limits. Results appear on a body map and in trend charts, with plain-language guidance on what the result may mean, what to do, and when to contact ground. It is decision support and never offers a diagnosis. This is a planning document only. No code will be written until the hackathon begins, and we will confirm with the organizers whether earlier personal components may be reused.

### The problem

On long missions, communication with Earth can be delayed or lost, and crew may need to interpret their own health data without a physician present. A reading that is normal for one person can signal trouble for another. A useful tool must work offline, learn each astronaut's personal norm, and explain itself in terms a non-specialist can act on.

### What it does

The core loop is: a prompted check-in of measurements and actions, a status check against the person's baseline and sourced limits, a body map and charts showing status at a glance, and a guidance card listing likely contributors, suggested actions, a re-measurement, and a clear statement of when to contact ground. Severity is shown with an icon and text as well as color. Daily prompts adapt to the mission environment (station, transit, rover or surface base), including available equipment and communication delay. A blackout mode makes the offline state visible and exports a relay summary of flagged statuses, actions and open contact-ground items for when contact returns. A progress view tracks streaks and a weekly score that rewards completing check-ins, never health outcomes.

### How the status engine works

For each indicator, the engine builds a baseline from the last 14 days of readings (at least five required, otherwise the status is gray with a plain "not enough data" message). Each new reading is scored by its distance from the personal median, using a robust spread estimate. A drift detector catches slow shifts that single readings miss, such as resting heart rate creeping up over several days, and a simple forecast projects three to seven days ahead with an uncertainty band. Final severity is the worse of the personal-baseline result and the result against sourced limits, always with written reasons such as "5 days above your usual range." Numeric thresholds in the first version are placeholders to tune on synthetic data, not clinical values.

### Safety and honesty

A permanent footer reads "Decision support, not a diagnosis." All demonstration data is labeled SIMULATED. No guidance appears without a citation: every guidance rule and action prompt must link to at least one source, enforced by validation and an automated test, and safety limits come only from cited sources. Data stays on the device and is exported only on request.

### Technical approach

Everything is written in Python. The app uses Django 5 with a local SQLite database and server-rendered pages. HTMX handles interactions such as clicking a body region, Plotly draws the charts, and the body map is an inline SVG. HTMX and Plotly are bundled in the repository, so nothing loads from the internet, and an automated test fails if any external web address appears in the templates. The calculations sit in a separate pure-Python package depending only on NumPy, which keeps them easy to unit test. As a stretch feature, a small on-device language model (about one to three billion parameters, run through llama-cpp-python, off by default) can reword the selected guidance in plainer language. It sees only rule text, its output is checked for invented numbers and a missing contact-ground statement, citations always come from stored sources, and any failure falls back to the original text.

### Demonstration data and testing

A seeded simulator generates repeatable synthetic data for four scenarios: a calm week, a drift from day six with resting heart rate up and sleep down, a fever during a blackout, and a mood decline with less exercise during isolation. Tests cover the engine (missing data, outliers, drift detection, no false alarms on the calm week), each scenario's expected severities, the no-external-URL rule, every page, and the source requirement. The final check is a full manual run-through in airplane mode.

### Delivery plan and risks

We build a working vertical slice first: setup, models and simulator, then the status engine, body map and check-in flow, trend charts, cited guidance, drift and forecasting, blackout mode, actions and progress, and finally polish and rehearsal. If time slips, we cut in this order: language-model rewording, a neural-network forecast comparison, scoring features, and extra environment profiles. The body map, check-in, status engine and sourced guidance are never cut. Open items are the Resources tab contents (which set the final indicators and sources), organizer rulings on code reuse and pre-downloading model weights, the demonstration hardware and whether the language-model library installs cleanly on it, and team size and roles.

---

## 3. AstroPulse: Code Specification v3 (Python / Django)


Planning document only. No project code is written until the hackathon begins (the challenge page says not to start work before then). Confirm with organizers whether reusing earlier personal components is allowed.

**Source of truth:** the official challenge text for "Create Health Monitoring Software for Astronauts on Space Missions" (Intermediate). Resources tab contents are still to be confirmed.

---

### 1. Product summary

Offline-first, on-device health self-assessment tool for astronauts. Core loop:

1. Prompted check-in (measurements and actions)
2. Status engine compares values to the person's own baseline and to sourced safety limits
3. Body map and charts show status at a glance
4. Sourced guidance explains what it means and what to do, including when to contact ground

Positioned as decision support, never diagnosis.

### 2. Stack (all Python)

| Layer | Choice | Reason |
|---|---|---|
| Web framework | Django 5 | Batteries included: ORM, admin, forms, templates, test client |
| Database | SQLite (local file) | Zero setup, data stays on device |
| UI | Django templates + HTMX (vendored static file) | Interactivity without writing JavaScript: clickable body map and partial page updates via HTML attributes |
| Charts | Plotly (Python API) with the plotly.js bundle served locally | Interactive, dynamic charts defined entirely in Python, no CDN |
| Body map | Inline SVG rendered by a Django template, regions wired with `hx-get` | Clickable, color-coded, no custom JS |
| Engines | Plain Python package, NumPy only (optional statsmodels for forecast) | No Django imports, so easy to unit test |
| Tests | pytest + pytest-django | Engine unit tests and scenario tests |
| Optional LLM | llama-cpp-python with a small quantized GGUF model, behind a feature flag and an adapter interface | Plain-language rephrasing of sourced rules, stretch only (see 6.1) |
| Packaging | venv + pinned `requirements.txt` | Reproducible install on the demo machine |

Honest note: a browser UI always runs some JavaScript. Here it is vendored libraries (HTMX, plotly.js), and the team writes only Python and HTML. If the team wants zero browser JS concerns, NiceGUI or Streamlit are alternatives, but Django gives better structure for models, guidance rules and testing.

**Offline rules**
- App is served from localhost (`python manage.py runserver`), so it works with no network.
- No CDN links, no external fonts, no analytics. A test scans templates for `http://` and `https://` and fails on any external URL.
- Static assets are vendored in the repo.

### 3. Repository layout

```
astropulse/
  manage.py
  requirements.txt
  config/                     # settings, urls, wsgi
  engine/                     # pure Python, no Django imports
    baseline.py
    drift.py
    status.py
    forecast.py
    types.py                  # dataclasses shared with Django layer
  apps/
    core/                     # Astronaut, EnvironmentProfile, layout, context processors
    measurements/             # Measurement, ActionLog, check-in views and forms
    knowledge/                # IndicatorDef, GuidanceRule, ActionDef, Source + JSON fixtures
    guidance/                 # rule matching, citation rendering, llm.py (optional rephrase adapter)
    scheduler/                # daily prompt generation
    gamification/             # streaks, weekly score
    relay/                    # blackout banner, relay summary export
    simulator/                # synthetic data + management commands
  templates/
    base.html
    bodymap/                  # figure.svg, region_panel.html
    checkin/
    trends/
    guidance/
    relay/
  static/
    vendor/                   # htmx.min.js, plotly.min.js (local copies)
    css/
  tests/
    engine/
    scenarios/
    test_offline_templates.py
  code_spec.md
```

### 4. Django models

```python
# apps/core/models.py
class Astronaut(models.Model):
    callsign = models.CharField(max_length=40, unique=True)
    is_simulated = models.BooleanField(default=True)   # shown in UI as SIMULATED

class EnvironmentProfile(models.Model):
    key = models.CharField(max_length=20, unique=True)  # station | transit | rover | surface_base
    name = models.CharField(max_length=60)
    comms_delay_minutes = models.PositiveIntegerField()
    equipment = models.JSONField(default=list)           # gates which measurements are offered
    emphasized_hazards = models.JSONField(default=list)

# apps/measurements/models.py
class Measurement(models.Model):
    astronaut = models.ForeignKey(Astronaut, on_delete=models.CASCADE)
    indicator = models.CharField(max_length=30)          # heart_rate, blood_pressure, ...
    value = models.FloatField(null=True)                 # null when skipped
    value_secondary = models.FloatField(null=True)       # diastolic for BP
    unit = models.CharField(max_length=15)
    context = models.CharField(max_length=15, blank=True)  # rest | exercise | post_meal
    taken_at = models.DateTimeField()
    source = models.CharField(max_length=20, default="manual")  # manual | simulated
    missing = models.BooleanField(default=False)

class ActionLog(models.Model):
    astronaut = models.ForeignKey(Astronaut, on_delete=models.CASCADE)
    action_key = models.CharField(max_length=40)
    completed_at = models.DateTimeField()
    duration_min = models.PositiveIntegerField(null=True)

# apps/knowledge/models.py
class Source(models.Model):
    key = models.SlugField(unique=True)
    title = models.CharField(max_length=200)
    publisher = models.CharField(max_length=100)         # NASA HRP or other agency
    url = models.URLField(blank=True)
    note = models.TextField(blank=True)                  # paraphrased pointer, not copied text

class IndicatorDef(models.Model):
    key = models.CharField(max_length=30, unique=True)
    display_name = models.CharField(max_length=60)
    why_measure = models.TextField()
    how_to = models.JSONField(default=list)              # ordered steps
    hazards = models.JSONField(default=list)
    body_region = models.CharField(max_length=30)
    amber_low = models.FloatField(null=True); amber_high = models.FloatField(null=True)
    red_low = models.FloatField(null=True);   red_high = models.FloatField(null=True)
    limit_source = models.ForeignKey(Source, null=True, on_delete=models.PROTECT)

class GuidanceRule(models.Model):
    indicator = models.ForeignKey(IndicatorDef, on_delete=models.CASCADE)
    severities = models.JSONField(default=list)          # ["amber","red"]
    trend = models.CharField(max_length=15, blank=True)  # rising | falling | unstable
    likely_contributors = models.JSONField(default=list)
    crew_actions = models.JSONField(default=list)
    remeasure = models.TextField(blank=True)
    contact_ground_if = models.TextField()
    sources = models.ManyToManyField(Source)             # required: no source, no rule

class ActionDef(models.Model):                           # action prompts
    key = models.CharField(max_length=40, unique=True)
    display_name = models.CharField(max_length=80)
    counters_hazards = models.JSONField(default=list)
    linked_indicators = models.JSONField(default=list)
    instructions = models.JSONField(default=list)
    suggested_frequency = models.CharField(max_length=60)
    sources = models.ManyToManyField(Source)
```

Rule: a `GuidanceRule` or `ActionDef` without at least one `Source` fails validation (`clean()` plus a test).

### 5. Engine package (`engine/`, pure Python)

Dataclasses in `engine/types.py`:

```python
@dataclass
class Point: t: datetime; value: float; context: str = ""

@dataclass
class IndicatorStatus:
    indicator: str
    severity: Literal["green", "amber", "red", "gray"]
    baseline_severity: str
    limit_severity: str
    reasons: list[str]
    confidence: Literal["low", "medium", "high"]
```

#### 5.1 `baseline.py`
- Window: last 14 days of valid points, same context where relevant.
- Minimum 5 points, otherwise returns `None` and status is gray.
- Center = median. Spread = 1.4826 x MAD, with a per-indicator floor.
- `z = (x - median) / spread`.

#### 5.2 `drift.py`
- One-sided CUSUM on z-scores, upward and downward.
- Starting parameters: slack `k = 0.5`, threshold `h = 4`. Tune on synthetic data.
- Returns direction, start time and strength, or `None`.

#### 5.3 `status.py`
- Baseline severity from |z| and drift (placeholders: amber at |z| >= 2, red at |z| >= 3 or strong drift).
- Limit severity from `IndicatorDef` limits (sourced values only).
- Final severity is the worse of the two. Gray when there is no baseline and no limits.
- Always fills `reasons` (for example "5 days above your usual range").
- Thresholds are placeholders to tune, not clinical values.

#### 5.4 `forecast.py`
- Simple exponential smoothing (own implementation, or statsmodels if installed), 3 to 7 day horizon with an interval.
- Flags points outside the expected band. Below the minimum data, returns "not enough data".
- A GRU comparison is a stretch goal, only worth including if it beats the simple model on synthetic data.

### 6. Django service layer

- `apps/measurements/services.py`: loads `Measurement` rows into `Point` lists, calls the engine, caches a `StatusSnapshot` per indicator after each check-in.
- `apps/guidance/services.py`: given a status and trend, selects matching `GuidanceRule`s, resolves sources, returns template-ready context. The optional LLM rephrase (6.1) receives only the selected rule text. The templated text is always the default and the fallback.
- `apps/scheduler/services.py`: builds the daily prompt list (measurements and action prompts) from the environment profile and equipment, tracks skipped prompts, and backs off after repeated skips.
- `apps/gamification/services.py`: streaks, action completion, weekly crew health score. The score rewards completion and consistency, never health outcomes.

#### 6.1 Optional LLM layer (llama-cpp-python)

Decision: llama-cpp-python is the runtime. It sits behind a small adapter so the backend can be swapped later without touching views or guidance code.

**Adapter interface (`apps/guidance/llm.py`)**
```python
class Rephraser(Protocol):
    def rephrase(self, text: str, reading_level: str = "plain") -> str | None: ...

class NullRephraser:           # default: returns None, UI shows templated text
class LlamaCppRephraser:       # uses llama_cpp.Llama
class FakeRephraser:           # deterministic, used in tests
```
`get_rephraser()` reads settings and returns the right one. Any exception, timeout or failed validation returns `None`, so the UI falls back to the templated text.

**Settings**
```python
ASTROPULSE_LLM_ENABLED = False                 # feature flag, off by default
ASTROPULSE_LLM_MODEL_PATH = BASE_DIR / "models" / "<model>.gguf"
ASTROPULSE_LLM_N_CTX = 2048
ASTROPULSE_LLM_THREADS = <set after testing on demo machine>
ASTROPULSE_LLM_TIMEOUT_S = 8
```

**Model choice**
- Small instruction-tuned model (roughly 1B to 3B parameters) in a 4-bit GGUF quantization. Final pick after timing it on the demo machine.
- Weights are placed on disk before the event and are never downloaded at runtime. The `models/` folder is git-ignored. Confirm with organizers whether pre-downloading weights is allowed.
- Loaded once, lazily, as a module-level singleton on first use, so Django startup stays fast.

**Prompt and guardrails**
- Input is only the selected rule's text (contributors, actions, contact-ground line), never raw measurements or personal data.
- System prompt: rewrite in plain language, same meaning, no new facts, no new numbers, no diagnosis, keep every action and the contact-ground line.
- Low temperature, short max tokens.
- Output validation before display: reject if it adds digits not present in the input, drops the contact-ground statement, or exceeds a length bound. On rejection, show the templated text.
- Citations are rendered from the rule's `Source` rows, never from model output.
- Cache results in the database keyed by rule id, reading level and a hash of the input text, so the demo does not depend on live generation.
- UI labels rephrased text "Reworded by on-device model" and offers a one-click view of the original.

**Install notes**
- Prebuilt wheels may not exist for every platform and Python version, and a source build needs a C++ compiler. Test the install on the demo machine early in the event and pin the working version in `requirements.txt`.
- The layer works offline, so it stays available in blackout mode.

**Tests**
- Use `FakeRephraser` in all automated tests.
- Validation tests: added numbers, missing contact-ground line and over-length output are rejected and fall back.
- Settings test: with the flag off, `get_rephraser()` returns `NullRephraser` and no model file is touched.

### 7. URLs and views

| URL | View | Behavior |
|---|---|---|
| `/` | `home` | Body map, status colors, today's prompts, offline badge, environment banner |
| `/region/<key>/` | `region_panel` (HTMX partial) | Function, hazards, latest values, sparkline, reasons, guidance link |
| `/checkin/` | `checkin_start` | Starts the step flow |
| `/checkin/step/<n>/` | `checkin_step` (HTMX) | One measurement: how-to expander, input, skip button (recorded as missing) |
| `/trends/<indicator>/` | `trend_chart` | Plotly chart: values, baseline band, forecast band, event markers |
| `/guidance/<indicator>/` | `guidance_card` (HTMX partial) | Contributors, actions, re-measure, "contact ground if...", citations |
| `/actions/` | `action_list` | Action prompts, mark done, linked hazard |
| `/environment/` | `set_environment` (POST) | Switch profile, updates delay banner and emphasized hazards |
| `/relay/` | `relay_summary` | Blackout mode summary, downloadable JSON or text |
| `/progress/` | `progress` | Streaks, weekly score |

Body map SVG: each region is a `<g>` with `hx-get="/region/<key>/" hx-target="#panel"` and a CSS class from severity (`sev-green`, `sev-amber`, `sev-red`, `sev-gray`). Accessibility: severity is shown with an icon and text label as well as color, and regions are keyboard focusable.

### 8. Simulator (management commands)

Everything it generates is flagged `is_simulated=True` and badged **SIMULATED** in the UI.

- `python manage.py seed_kb`: loads Source, IndicatorDef, GuidanceRule, ActionDef and EnvironmentProfile fixtures.
- `python manage.py simulate --scenario <name> --days N --seed 42`
  - `calm_week`
  - `drift_day6` (resting HR rises, sleep falls)
  - `fever_blackout` (temperature and HR up, sleep down)
  - `isolation_mood` (mood declines, exercise drops)
- `python manage.py reset_demo`: wipes simulated data and reseeds.
- Per-astronaut baseline profile with daily noise and weekly variation. Seeded RNG for repeatable demos.

### 9. Blackout mode

- A session toggle shows a persistent banner and surfaces the relay summary link. The optional LLM layer runs locally, so it keeps working in blackout mode.
- Because the app is already fully local, the toggle makes the offline state visible rather than changing behavior. The offline-template test backs the claim.
- `relay_summary` packages the last N days: flagged statuses, actions taken, guidance shown, and open "contact ground if..." items.

### 10. Safety and honesty requirements

- Persistent footer: "Decision support, not a diagnosis."
- SIMULATED badge on all demo data.
- No guidance without a source (model validation plus test).
- "Not enough data" is a first-class state.
- Local-only storage, JSON export on request.

### 11. Testing

- `tests/engine/`: baseline (missing data, outliers), CUSUM (detects injected drift, no false alarms on `calm_week`), status combination.
- `tests/scenarios/`: run each simulator preset and assert expected severities on expected days.
- `tests/test_offline_templates.py`: fail on any external URL in templates and static CSS.
- Django test client: smoke test every URL, check HTMX partials return 200.
- Validation tests: rules and actions without sources are rejected.
- Manual: airplane-mode run-through of the full demo script.

### 12. Build order (during the event)

1. Project setup, models, `seed_kb` fixtures skeleton, simulator
2. Engine: baseline, status, tests
3. Body map, region panel, check-in flow (vertical slice)
4. Plotly trend charts
5. Knowledge base content and guidance cards with citations
6. Drift, forecast, environment profiles
7. Blackout mode and relay summary
8. Action prompts and gamification
9. Polish, demo rehearsal
10. Optional LLM rephrase

**Cut order if time slips:** LLM rephrase, GRU, gamification, extra environment profiles. Never cut: body map, check-in, status engine, sourced guidance.

### 13. Suggested dependencies

```
Django>=5.0
numpy
plotly
pytest
pytest-django
# optional
statsmodels
llama-cpp-python   # pin the version that installs cleanly on the demo machine
```

HTMX and plotly.js are vendored into `static/vendor/`.

### 14. Open items

- Resources tab contents (data, documents, imaging)
- Organizer ruling on reusing prior components
- Final indicator list after reading Resources
- Source documents shortlist for the knowledge base
- Demo hardware (laptop or tablet-class) and whether llama-cpp-python installs cleanly there (prebuilt wheel vs. compiler)
- Which small GGUF model to use, decided after timing it on the demo machine
- Organizer ruling on pre-downloading model weights
- Team size and role split
