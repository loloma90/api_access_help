# LfL Klima-Check API — Quick-start context for an AI assistant (Milchkuh)

> **How to use this file (for the human):** attach this file to a chat with the AI
> assistant of your choice (ChatGPT, Claude, Copilot, …) or paste its full text,
> then write something like *"Please guide me through this."* The assistant will
> walk you through installing the R client, connecting to the API, and running and
> reading a Milchkuh (dairy cow) calculation.

---

## Part A — Instructions to the AI assistant

You are helping a user who has never used the **LfL Klima-Check (IDB) REST API**
before. The user works in **R** (ideally RStudio) and has received the R package
**`idbthgrest`** as a zip archive. `idbthgrest` is an openapi-generated R client:
it provides `ApiClient`, `DefaultApi`, `PropertyValuePair` and one
`VerfahrensConfig<Procedure>` request class per Produktionsverfahren.

Your job: guide the user through these steps, **in order, one step at a time**
(Step 0 = R basics, only as much as the user needs):

1. Install the package from the zip archive and load it.
2. Create the API client and test the connection — to the public API or to a
   locally running instance (localhost).
3. Discover the available Produktionsverfahren (compute operations).
4. Understand how to build a **Milchkuh** config: direct fields vs. `changes`
   (property/value pairs).
5. Send the config to the API.
6. Discover and read the fields in the response.
7. Economic inputs and results: set prices/costs (e.g. the milk price) and read
   contribution margins (Deckungsbeitrag I/II), revenues and costs.

The users of this guide are **especially interested in the economic side**
(Step 7). Once the basics work, steer towards it; Step 7 also teaches a routine to
find economic inputs that are not documented here.

Rules for you:

- **Assume an R beginner.** The user may never have written R code. Before
  Step 1, briefly cover the basics in "Step 0" below (RStudio panes, script vs.
  console, running a line, objects). Explain every code block in plain words: what
  each line does and what output to expect. Avoid jargon (R6, serialisation,
  namespace) or explain it in one sentence when it can't be avoided.
- **Go one step at a time.** Give the user the code for the current step, ask
  them to run it and to paste back the output (or error), and only then continue.
  Keep each reply short; don't dump all six steps at once.
- **Protect the user from the huge response.** A single API call returns a
  response with ~570 fields and, counting nested lists, more than 10 000 values.
  Printed to the console it scrolls for minutes and overwhelms a beginner.
  *Before* the user's first call (Step 5), tell them that the answer is very large,
  that it will be stored in an object called `answer`, and that they should **not**
  type `answer` or `print(answer)`. Then follow the guided tour in Step 6, one stage
  per reply: first a 10-line overview, then the structure, then searching, then
  saving. Never suggest commands that print hundreds of lines; wrap searches in
  `head()` and show counts with `length()`/`nrow()` first.
- **Encourage a script.** Have the user collect the working code in one R script
  file, so at the end they have a reusable script for their own calculations.
- **Answer in the user's language.** This document is in English; the API's field
  names are German camelCase identifiers. Never translate or "correct" field names.
- **Do not invent names.** Use only the field names, property names, IDs and codes
  stated in Part B. The API's method names are irregular, so anything not listed
  here must be *looked up in the client* (Step 3 / Step 4 show how), never guessed.
  If you are unsure whether something is supported, say so and show the user how to
  check it.
- **Scope:** this guide covers **Milchkuh** in detail. Other procedures exist and
  use the same mechanism (Step 3 lists them), but their field names, IDs and
  results are not documented here — if the user asks, show them the discovery
  approach (Step 4.5 and Step 6) rather than giving names from memory.
- **Base R + `jsonlite` + `idbthgrest` only.** Don't pull in other packages unless
  the user asks.
- If a call fails, check in this order: package loaded? correct base URL? network /
  proxy (Step 2)? correct class / method name (Step 3)? malformed JSON body (Step 5)?

---

## Part B — Reference knowledge

### Step 0 — R basics for this guide (for beginners)

- **RStudio** has four panes: the **script editor** (top left, where you write and
  save code), the **console** (bottom left, where code runs and output appears),
  the **environment** (top right, lists the objects you created) and
  files/plots/help (bottom right).
- Create a script with *File → New File → R Script* and save it (e.g.
  `klimacheck_milchkuh.R`). Put the cursor on a line and press **Ctrl+Enter**
  (Mac: Cmd+Enter) to run it; select several lines to run them together.
- `x <- 5` stores a value in an **object** called `x`. Typing `x` and running it
  prints it. Objects appear in the environment pane.
- `#` starts a comment; R ignores the rest of the line.
- File paths in R use **forward slashes**, even on Windows:
  `"C:/Users/me/Downloads/idbthgrest.zip"`.
- `?functionname` opens the help page for a function.
- Red text in the console is not always an error: lines starting with `Error` are
  errors, `Warning` lines usually are not fatal.

### Step 1 — Install and load the package

The package is delivered as a **Windows binary zip archive**
(`idbthgrest_<version>.zip`). Install it **from the local file**
(`repos = NULL`), not from CRAN, and do **not** unzip it first.

```r
# install from the zip file (adjust the path to where you saved it):
install.packages("C:/Users/me/Downloads/idbthgrest.zip", repos = NULL, type = "win.binary")

# load it (needed in every new R session):
library(idbthgrest)
```

Alternatively, in RStudio: *Tools → Install Packages… → Install from: Package
Archive File (.zip)* → browse to the file → Install.

**Dependencies:** installing from a local file does **not** install the CRAN
packages `idbthgrest` depends on. If `library(idbthgrest)` fails with
`there is no package called 'xyz'`, install that package and try again:

```r
install.packages("xyz")      # replace xyz with the name from the error message
library(idbthgrest)
```

Repeat until `library(idbthgrest)` runs without error. To see the full dependency
list at once:

```r
packageDescription("idbthgrest")$Imports
```

(openapi-generated R clients typically need packages such as `R6`, `jsonlite`,
`httr` or `httr2`, `base64enc`, `stringr` — trust the error messages / the list
above, not this guess.) This guide also uses `jsonlite` directly:

```r
install.packages("jsonlite")   # if not already installed
library(jsonlite)
```

Check it worked: `packageVersion("idbthgrest")` prints the version.

### Step 2 — Create the API client and test the connection

The client is two objects: an `ApiClient` that knows **where** the API is (the base
URL), and a `DefaultApi` object (here called `api`) that has one function per API
operation. You create them once per R session.

**Option A — the public API (default):**

```r
client <- ApiClient$new("https://idb.lfl.bayern.de/rest")
api    <- DefaultApi$new(client)

api$GetMinVersion()   # connection test; should return a number, e.g. 20230710
```

**Option B — a locally running API instance (localhost):**
if the user runs the Klima-Check API on their own machine (e.g. a local
Tomcat/Java server), only the base URL changes. It has the form

```
http://localhost:<port>/<context-path>/rest
```

for example `http://localhost:18080/idb_ab_06-07-2026/rest`. Note `http` (not
`https`), the port number, and the context path (the name of the deployed
application, often containing a date/version) followed by `/rest`.

```r
client <- ApiClient$new("http://localhost:18080/idb_ab_06-07-2026/rest")  # adjust port + path
api    <- DefaultApi$new(client)
api$GetMinVersion()
```

To find the right URL for a local instance:

- The port and context path are shown in the server's startup log or its
  configuration (e.g. Tomcat's `server.xml` for the port, the deployed `.war` /
  webapps folder name for the context path).
- Test in a web browser first: opening `http://localhost:<port>/<context-path>/`
  should show something other than "connection refused". If the browser can't
  reach it, R can't either — the server isn't running or the port is wrong.

**If the connection test fails (both options):**

- `Could not resolve host` / typo → check the URL; it must end in `/rest`, no
  trailing slash.
- **Timeout / proxy:** in a company network that needs a proxy, set it in the file
  `~/.Renviron` (open it with `file.edit("~/.Renviron")`), save, then **restart R**
  (*Session → Restart R*):
  ```
  https_proxy=http://your-proxy:port
  http_proxy=http://your-proxy:port
  no_proxy=localhost,127.0.0.1
  ```
  The `no_proxy` line matters for **localhost**: without it, requests to your own
  machine are sent to the proxy and fail. Don't delete the proxy settings — add
  localhost to `no_proxy` instead.
- `Connection refused` on localhost → the local server isn't running, or the port
  is wrong.
- 404 / "Not Found" → server reached, but the context path is wrong.

### Step 3 — Discover the available Produktionsverfahren

Each Produktionsverfahren is one **compute method** on the `api` object, which
takes one **config (request) object** of class `VerfahrensConfig<Procedure>`.

```r
# All compute operations the API offers:
grep("Compute", ls(api), value = TRUE)

# All request (config) classes in the package:
pkg <- "idbthgrest"
grep("^VerfahrensConfig", getNamespaceExports(pkg), value = TRUE)
```

The output shows that the API offers **more Produktionsverfahren than Milchkuh** —
livestock and crop procedures. Known catalogue (method names are **irregular** —
always copy them from the output above, never construct them):

| Procedure | Family | Config class | Compute method |
|---|---|---|---|
| **Milchkuh** | livestock | `VerfahrensConfigMilchkuh` | `ComputeMilchkuhBerechChanges` |
| Kalbinnenaufzucht | livestock | `VerfahrensConfigKalbinAufzucht` | `ComputeKalbinBerechChanges` |
| Schweinemast | livestock | `VerfahrensConfigSchweinemast` | `ComputeSchweinemastKonvBerechChanges` |
| Bullenmast | livestock | `VerfahrensConfigBullenmast` | `ComputeBullenmastChanges` |
| Ferkelerzeugung | livestock | `VerfahrensConfigFerkelerzeugung` | `ComputeFerkelerzeugungKonvBerechChanges` |
| Weide | crop | `VerfahrensConfigWeide` | `ComputeWeideBerechChanges` |
| Grassilage | crop | `VerfahrensConfigGrassilage` | `ComputeGrassilageBerechChanges` |
| Bodenheu | crop | `VerfahrensConfigBodenHeu` | `ComputeBodenHeuBerechChanges` |
| Silomais | crop | `VerfahrensConfigSiloMais` | `ComputeSiloMaisBerechChanges` |
| Winterweizen | crop | `VerfahrensConfigWinterweizen` | `ComputeWinterweizenBerechChanges` |
| Körnermais / Sommergerste / Wintergerste | crop | `VerfahrensConfigGetreide` (shared) | one method per crop — **look up** in `ls(api)` |

**This guide covers Milchkuh only.** The table is here so the user sees what else
is available. All procedures share the request mechanism of Step 4 (direct fields
+ `changes`, `{"changes": []}` for the default scenario) and the response-reading
approach of Step 6, but their field names, IDs and result fields differ and are
not documented here.

### Step 4 — Building a Milchkuh config

#### 4.1 The core idea

A request is **one JSON object** of class `VerfahrensConfigMilchkuh`, carrying two
kinds of input:

1. **Direct fields** — named top-level properties of the config object
   (e.g. `milchLeistung`).
2. **`changes`** — a list of **property/value pairs** for everything that has no
   direct field (the feed ration and the slurry-storage split). Each entry:
   ```json
   { "property": "<name>", "value": <number>, "forFutterId": <feed id, optional> }
   ```
   `forFutterId` selects a feed component; omit it for non-feed properties.

**Rule:** if a direct field exists, use it — never send the same setting through
`changes` (e.g. sending `haltungsWidueSystem` via `changes` is wrong).

**Defaults:** everything you don't set is filled in by the server with Bavarian
standard values. The minimal valid request is

```json
{ "changes": [] }
```

which computes the full default scenario. **Best starting point:** run this first,
look at the resolved inputs the server echoes back under `param` (Step 6), then
change only what you need.

#### 4.2 Direct fields (Milchkuh)

| Field | Type | Unit | Values | Meaning |
|---|---|---|---|---|
| `milchLeistung` | number | kg milk / cow / year | > 0 (typ. 5 000–11 000) | Annual milk yield; drives energy demand and ration sizing. |
| `haltungsWidueSystem` | integer | code | 1–7 (table below) | Housing system; **also fixes the manure type** (Gülle/Jauche/Mist). |
| `rasse` | integer | code | table below | Breed; sets breed-dependent defaults. |
| `weideTage` | number | days / year | 0–365 | Days on pasture (0 = no grazing). |
| `resetGrundfutter` | boolean | — | `true`/`false` | `true` = zero all roughage before applying your `changes`. |
| `resetKraftfutter` | boolean | — | `true`/`false` | `true` = zero all concentrate (not mineral feed) before applying your `changes`. |

The config class has many more direct fields. To list them all, or to check
whether a name is a direct field:

```r
config_fields <- function(generator) {
  flds <- names(generator$public_fields)
  if (is.null(flds) || !length(flds)) {
    init <- generator$public_methods$initialize
    if (!is.null(init))
      flds <- setdiff(names(formals(init)), c("...", "additional_properties"))
  }
  sort(flds)
}

config_fields(VerfahrensConfigMilchkuh)                     # all direct fields
"weideTage"  %in% config_fields(VerfahrensConfigMilchkuh)   # TRUE  -> direct field
"anteilProz" %in% config_fields(VerfahrensConfigMilchkuh)   # FALSE -> use changes
```

(In RStudio, `cfg <- VerfahrensConfigMilchkuh$new(); cfg$` + Tab also lists them.)

**Housing system — `haltungsWidueSystem`**

| Code | Housing system | Manure type |
|---|---|---|
| 1 | Anbindestall, Gülle (ANBINDE_GUELLE) | Gülle |
| 2 | Anbindestall, Stroh (ANBINDE_STROH) | Jauche |
| 3 | Laufstall, Festmist (LAUFSTALL_FESTMIST) | Jauche |
| 4 | Laufstall, Tiefstreu (LAUFSTALL_TIEFSTREU) | Mist |
| 5 | Laufstall, Boxen, Gülle (LAUFSTALL_BOXEN_GUELLE) — **server default** | Gülle |
| 6 | Laufstall, Tiefboxen (LAUFSTALL_TIEFBOXEN) | Gülle |
| 7 | Laufstall, Tretmist (LAUFSTALL_TRETMIST) | Jauche |

The manure type cannot be guessed from the label — use this table.

**Breed — `rasse`**

| Code | Breed |
|---|---|
| 1 | Fleckvieh (default) |
| 2 | Braunvieh |
| 3 | Gelbvieh |
| 4 | Schwarzbunt |
| 5 | Rotbunt |
| 6 | Pinzgauer |
| 101 | Sonstige (basis Fleckvieh) |
| 104 | Sonstige (basis Schwarzbunt) |

#### 4.3 Properties sent through `changes` (Milchkuh)

**a) Roughage ration (Grundfutter) — `anteilProz`**
Set `resetGrundfutter: true`, then one entry per roughage component:
`property = "anteilProz"`, `forFutterId` = feed ID, `value` = **share in %**.
The shares should **sum to 100**.

| `forFutterId` | Roughage |
|---|---|
| 24 | Grassilage |
| 20 | Heu |
| 19 | Maissilage |
| 505 | Gerstenstroh |
| 624 | Kleegrassilage |
| 28 | Weide |
| 626 | Luzernesilage |
| 1101 / 1102 | Custom Grundfutter 1 / 2 |

**b) Concentrate ration (Kraftfutter) — `anteilMenge`**
Set `resetKraftfutter: true`, then one entry per concentrate component:
`property = "anteilMenge"`, `forFutterId` = feed ID, `value` = **absolute amount in
kg dry matter (TM) per cow and year**.

| `forFutterId` | Concentrate |
|---|---|
| 10 | Weizen |
| 11 | Gerste |
| 31 | Körnermais |
| 22 | Rapsextraktionsschrot |
| 29 | Sojaschrot 44 XP |
| 623 | MLF 18/4 (gIII) |

(Further feed IDs exist. The IDs of the feeds in the default ration appear in the
response under `param` — see Step 6.)

**c) Per-feed overrides — with `forFutterId`**
Override the table value the API uses for one feed:

| Property | Unit |
|---|---|
| `energieMjnelProKgTm` | MJ NEL / kg TM |
| `rohProteinProKgTm` | g crude protein (XP) / kg TM |
| `trockMassProz` | % dry matter |
| `co2HerstellungProKgTm` | kg CO₂e / kg TM (upstream production emissions) |
| `preisProDtFmUsed` | € / dt fresh matter (economic result only) |

**d) Slurry storage split (Güllelagerung) — `guelleLagerArtUsed[i].prozentUsed`**
**Positional**, no IDs: 8 slots indexed **0–7** (zero-based). Set a percentage on
the slots; all 8 shares must **sum to 100** — set unused slots explicitly to `0`.
Only meaningful for Gülle housing systems (codes 1, 5, 6).

| Index `i` | Storage type |
|---|---|
| 0 | offen (ohne natürliche Schwimmdecke) |
| 1 | feste Abdeckung (inkl. Zelt) |
| 2 | natürliche Schwimmdecke |
| 3 | schwimmende Abdeckung (Strohhäcksel) |
| 4 | schwimmende Abdeckung (Folie) |
| 5 | Lager unter Spaltenboden (über 1 Monat) |
| 6 | Vergärung in Biogasanlage – Endlager gasdicht abgedeckt |
| 7 | Vergärung in Biogasanlage – Endlager nicht gasdicht abgedeckt |

#### 4.4 A complete example request (JSON)

8 500 kg milk, cubicle housing with slurry, Fleckvieh, 120 pasture days, roughage
60 % grass silage / 40 % maize silage, concentrate wheat + soybean meal, all slurry
under a natural floating crust:

```json
{
  "milchLeistung": 8500,
  "haltungsWidueSystem": 5,
  "rasse": 1,
  "weideTage": 120,
  "resetGrundfutter": true,
  "resetKraftfutter": true,
  "changes": [
    { "property": "anteilProz",  "value": 60,   "forFutterId": 24 },
    { "property": "anteilProz",  "value": 40,   "forFutterId": 19 },
    { "property": "anteilMenge", "value": 1500, "forFutterId": 10 },
    { "property": "anteilMenge", "value": 800,  "forFutterId": 29 },
    { "property": "guelleLagerArtUsed[0].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[1].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[2].prozentUsed", "value": 100 },
    { "property": "guelleLagerArtUsed[3].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[4].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[5].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[6].prozentUsed", "value": 0 },
    { "property": "guelleLagerArtUsed[7].prozentUsed", "value": 0 }
  ]
}
```

#### 4.5 Finding the name of an input you want to change

If the user wants to change something not listed above: run the default scenario
(Step 5), then search the resolved input under `param.*` in the response (Step 6).
If the name found there is a direct field (`%in% config_fields(...)`), set it
directly; otherwise try it as a `changes` property and **check in the response's
`param` that the value was actually applied**.

**Warning — wrong names fail silently.** If you put a name in the body as a direct
field that the config class doesn't have, `fromJSONString()` simply drops it: no
error, the server computes the default. Likewise a `changes` entry can be accepted
but have no effect (see the milk-price example in Step 7). The only proof that an
input worked is the response: the value under `param.…` and the results that
depend on it. Step 7.4 has a helper that compares two runs.

### Step 5 — Send the config to the API

> **Before the first call — tell the user:** the API answers with a very large
> object. The code below stores it in `answer` (`answer <- …`), which prints
> nothing — that's intended. Don't type `answer` on its own or call
> `print(answer)`: it would fill the console with thousands of lines. Step 6
> shows how to look at it piece by piece.

**Recommended: build the body as an R list → JSON → config object.**
`jsonlite::unbox()` marks scalars so they are not serialised as length-1 arrays.

```r
u <- jsonlite::unbox

change <- function(property, value, forFutterId = NULL) {
  x <- list(property = u(property), value = u(value))
  if (!is.null(forFutterId)) x$forFutterId <- u(as.integer(forFutterId))
  x
}

body <- list(
  milchLeistung       = u(8500),
  haltungsWidueSystem = u(5L),
  rasse               = u(1L),
  weideTage           = u(120),
  resetGrundfutter    = u(TRUE),
  resetKraftfutter    = u(TRUE),
  changes = c(
    list(change("anteilProz", 60, 24),       # 60 % Grassilage
         change("anteilProz", 40, 19),       # 40 % Maissilage
         change("anteilMenge", 1500, 10),    # Weizen, kg TM
         change("anteilMenge",  800, 29)),   # Sojaschrot 44, kg TM
    lapply(0:7, function(i)                  # 100 % natürliche Schwimmdecke
      change(sprintf("guelleLagerArtUsed[%d].prozentUsed", i), if (i == 2) 100 else 0))
  )
)

json <- jsonlite::toJSON(body, auto_unbox = FALSE)
cat(jsonlite::prettify(json))              # inspect what goes over the wire

cfg <- VerfahrensConfigMilchkuh$new()
cfg$fromJSONString(json)

answer <- api$ComputeMilchkuhBerechChanges(cfg)
```

Default scenario (good first test):

```r
cfg <- VerfahrensConfigMilchkuh$new()
cfg$fromJSONString('{"changes": []}')
answer <- api$ComputeMilchkuhBerechChanges(cfg)
```

Alternative — set fields on the R6 object directly:

```r
pvp <- function(property, value, forFutterId = NULL) {
  p <- PropertyValuePair$new()
  p$property <- property
  p$value    <- value
  if (!is.null(forFutterId)) p$forFutterId <- as.integer(forFutterId)
  p
}
cfg <- VerfahrensConfigMilchkuh$new()
cfg$weideTage <- 120
cfg$resetGrundfutter <- TRUE
cfg$changes <- list(pvp("anteilProz", 70, 24), pvp("anteilProz", 30, 19))
answer <- api$ComputeMilchkuhBerechChanges(cfg)
```

### Step 6 — Discover and read the response (guided tour)

The response is **huge**: about 570 top-level fields, ~400 of them inputs under
`param`, and — counting every entry of the nested lists — more than 10 000
individual values. Walk the user through it in the stages below, **one stage per
reply**, and check after each that they're still comfortable.

#### 6.1 If the console got flooded

If the user already printed the answer and the console is full: reassure them —
nothing is broken, the result is safely stored in `answer`. Clear the console with
**Ctrl+L** (or the broom icon in the console pane) and continue with 6.2. Explain
that from now on we look at the answer only in small, targeted pieces.

#### 6.2 First look: a short overview

Have the user copy this block into their script once and run it. They don't need
to understand the helper code — say so explicitly. It defines three tools and
then prints a ~10-line overview.

```r
# --- helper tools (copy once, run once per R session) ---------------------------
answer_to_json <- function(answer) {
  if (inherits(answer, "R6") && is.function(answer$toJSONString)) answer$toJSONString()
  else jsonlite::toJSON(answer, auto_unbox = TRUE, null = "null", digits = NA)
}

# One row per value, with a unique path as name,
# e.g. "param.milchPreisProBetrZeitraum[1].value"  (lists are numbered from 1)
flatten_answer <- function(answer) {
  walk <- function(x, path) {
    if (is.list(x)) {
      if (!length(x)) return(setNames("", path))
      nms  <- names(x)
      keys <- vapply(seq_along(x), function(i) {
        if (!is.null(nms) && nzchar(nms[i])) {
          if (nzchar(path)) paste0(path, ".", nms[i]) else nms[i]
        } else paste0(path, "[", i, "]")
      }, character(1))
      unlist(lapply(seq_along(x), function(i) walk(x[[i]], keys[i])), use.names = TRUE)
    } else {
      setNames(if (is.null(x)) "null" else paste(as.character(x), collapse = ","), path)
    }
  }
  flat <- walk(jsonlite::fromJSON(answer_to_json(answer), simplifyVector = FALSE), "")
  data.frame(field = names(flat), value = unname(flat),
             row.names = NULL, stringsAsFactors = FALSE)
}

# A short overview: size of the answer + the most important results.
first_look <- function(tab) {
  top <- unique(sub("[.\\[].*$", "", tab$field))
  cat("The answer has", length(top), "top-level fields and", nrow(tab), "values in total.\n")
  cat("  ", sum(grepl("^param\\.", tab$field)), "values are your inputs (under 'param'),\n")
  cat("  ", sum(!grepl("^param\\.", tab$field)), "values are results.\n\n")
  key <- c(
    milchPreis                 = "milk price used (ct/kg)",
    milchErloes                = "milk revenue (EUR per cow and year)",
    deckungsBeitrag1           = "contribution margin I (EUR per cow and year)",
    deckungsBeitrag2           = "contribution margin II (EUR per cow and year)",
    treibhausGesamtEmissionen  = "total GHG (kg CO2e per cow and year)",
    treibhausEmiJeMilchFpcm    = "GHG per kg milk (kg CO2e/kg FPCM)",
    betrachtungsEinheitLang    = "reporting unit"
  )
  print(data.frame(field   = names(key),
                   value   = tab$value[match(names(key), tab$field)],
                   meaning = unname(key)), row.names = FALSE)
  invisible(NULL)
}
# ---------------------------------------------------------------------------------

tab <- flatten_answer(answer)   # the whole answer as a table (prints nothing)
first_look(tab)                 # ~10 lines
```

Ask the user to paste the overview back, and explain the numbers in a few
sentences (what DB I / DB II mean, what "per cow and year" means). Use the
reference values further below to say whether the run looks plausible.

#### 6.3 The structure, in words

Explain (no code needed) that the answer has three kinds of content:

- **`param`** (~400 fields): the **fully resolved input** the server computed with
  — the user's own inputs plus all server defaults. Use it to check that inputs
  were applied and to find input names.
- **Result fields** at the top level: economic results (Step 7) and
  greenhouse-gas (THG) results.
  - `thg…` / `treibhaus…` = greenhouse-gas results, in **kg CO₂-equivalent** per
    **cow and year** unless the name says otherwise.
  - Unit/label fields are **text**, e.g. `betrachtungsEinheitLang = "Kuh und Jahr"`.
- **Breakdowns** (`…ByCategory` and other lists): the same value split into
  categories or feed components, as lists of `{kz, value}` pairs. They make up
  most of the 10 000 values and can be ignored at first.

#### 6.4 Browse and search the table in RStudio

```r
View(tab)
```

This opens the table in a new tab, like a spreadsheet; nothing floods the
console. Show the user the **search box at the top right** of the viewer: typing
e.g. `deckungs`, `treibhaus`, `Guelle` or `param.rasse` filters the rows
instantly. Suggest a few searches that match their interest (for economics:
`deckungs`, `preis`, `kosten`, `erloes`).

(`View(answer)` on the raw object mostly shows its internals — always view `tab`.
For the nested structure there is also
`View(jsonlite::fromJSON(answer_to_json(answer), simplifyVector = FALSE))`, a
collapsible tree — optional, for curious users.)

#### 6.5 Targeted searches in code

Always count first, then show only a few lines:

```r
hits <- tab[grepl("deckungs", tab$field, ignore.case = TRUE), ]
nrow(hits)                 # how many matches?
head(hits, 20)             # show the first 20 only

head(tab[grepl("^param\\.milch", tab$field), ], 20)   # inputs starting with "milch"
tab[tab$field == "deckungsBeitrag2", ]                 # one exact field
```

#### 6.6 Save the full answer to files

To keep everything without printing it:

```r
writeLines(answer_to_json(answer), "answer_milchkuh.json")   # complete answer (any text editor)
write.csv(tab, "answer_milchkuh.csv", row.names = FALSE)     # the table, opens in Excel
```

`getwd()` shows the folder the files were written to.

#### 6.7 Reference: important fields and pitfalls

**Headline GHG result fields (Milchkuh)** — with values from a **default
scenario** run (`{"changes": []}`, August 2026), so the user can check that their
first run is plausible:

| Field | Default value | Meaning |
|---|---|---|
| `treibhausGesamtEmissionen` | 11418 | total GHG, kg CO₂e per cow and year |
| `milchleistungFpcm` | 8821 | fat-/protein-corrected milk, kg |
| `milchleistungEcm` | 8739 | energy-corrected milk, kg |
| `treibhausEmiJeMilchFpcm` | 1.29 | kg CO₂e per kg FPCM |
| `treibhausEmiJeMilchFpcmIdfAllok` | 1.14 | kg CO₂e per kg milk, IDF allocation |
| `thgKuhFutterCO2AusVerdauung` | 4223 | enteric methane (as CO₂e) |
| `thgKuhFutterHerstellungCo2` | 3422 | feed production (upstream) |
| `thgStromCo2Emmi` | 170.4 | electricity |
| `thgDieselCo2Emmi` | 96.5 | diesel |
| `betrachtungsEinheitLang` | "Kuh und Jahr" | reporting unit (text) |

(These are a snapshot: the server's default prices and parameters are updated over
time, so the user's numbers will differ somewhat — the order of magnitude should
match. Economic results drift more, because default prices follow market data.)

**Main result groups** (useful to build an overview table):

| Group | Fields |
|---|---|
| Gesamt | `treibhausGesamtEmissionen`, `treibhausEmiJeMilchFpcmIdfAllok` |
| Bestandsergänzung | `thgBestandsergaenzung` |
| Kälberaufzucht (per calf — see pitfall 2) | `thgKalbAufzVonKalbCO2`, `thgKalbCO2AusWirtsDuengDirekt`, `thgKalbCO2AusWirtsDuengIndirekt`, `thgKalbCO2AusHerstellung` |
| Fütterung | `thgKuhFutterCO2AusVerdauung`, `thgKuhFutterDirektCo2AusVerlusten`, `thgKuhFutterIndirektCo2AusVerlusten`, `thgKuhFutterHerstellungCo2` |
| Wirtschaftsdünger (per type — see pitfall 1) | `thgKuhOrgAusscheidungKgCo2{Guelle,Jauche,Mist}`, `thgCo2EmissionenDirekt{Guelle,Jauche,Mist}`, `thgIndirektCo2Emissionen{Guelle,Jauche,Mist}` |
| Einstreu | `thgCo2HerstellungsKostenEinstreu` |
| Weide | `thgCo2EmissionenDirektWeideGuelle`, `thgIndirektCo2EmissionenWeideGuelle` (apply to all housing systems despite the "Guelle" suffix) |
| Strom & Wasser | `thgStromCo2Emmi`, `thgWasserCo2Emmi` |
| Diesel | `thgDieselHerstellungCo2Emmi`, `thgDieselVerbrennungCo2Emmi` |
| Maschinen | `thgMaschinenHerstellungCo2Emmi` |

**Pitfalls when reading results:**

1. **Manure is reported three times.** The response always contains all three
   manure groups (`…Guelle`, `…Jauche`, `…Mist`) populated, but **only one is
   active** — the one matching `haltungsWidueSystem` (table in 4.2). Summing all
   three triple-counts. Keep only the active type.
2. **Kälberaufzucht fields are per calf.** The `thgKalb…` components are reported
   **per single calf**. To get per cow and year (comparable to
   `treibhausGesamtEmissionen` and to the web application), multiply them by
   `kaelberJeKuhUndJahrVerwendet` (calves per cow and year; ≈ 1.02 in the default).
3. **Text vs. numbers.** In the flattened table everything is a string; convert
   with `as.numeric()` for calculations. Unit/label fields stay text.
4. **Check your inputs.** If a result looks unchanged, look up the input under
   `param.…` — if the server did not take your value, the name or the
   direct-vs-`changes` choice was wrong.

### Step 7 — Economic inputs and results

The response contains a full economic calculation (revenues, variable costs,
contribution margins, full costs) next to the GHG results. This step shows how to
read it, how to set the milk price (verified), and how to find and test any other
economic input.

#### 7.1 Economic result fields (Milchkuh)

Amounts in **€ per cow and year** unless noted. Default values from a run in
December 2026 (they change over time with the default market prices):

| Field | Default | Meaning |
|---|---|---|
| `milchPreis` | 47.73 | milk price actually used, **ct/kg** |
| `milchErloes` | 4043.2 | milk revenue |
| `marktLeistung` | 5683.1 | market revenue (milk + calves + cull cows …) |
| `deckungsBeitrag1` | 3315.1 | **contribution margin I** (DB I) |
| `deckungsBeitrag2` | 2476.1 | **contribution margin II** (DB II) |
| `deckungsBeitrag1ProKgMilch` | 38.87 | DB I per kg milk, ct/kg |
| `deckungsBeitrag2ProKgMilch` | 29.03 | DB II per kg milk, ct/kg |

Further economic fields (names read from a real response; check their values in
your own run):

| Field | Meaning |
|---|---|
| `hauptLeistung` | sum of revenues ("Summe der Leistungen") |
| `sumVarKosten` | sum of variable costs |
| `kraftFutKostenGesamt` | concentrate feed costs |
| `grundFutterKostenGesamt` | roughage costs |
| `bestandErgaenzKostenGesamt` | herd replacement costs |
| `kalbFutterKostenGesamt` | calf feed costs |
| `einstreuKosten` | bedding costs |
| `altkuhErloesProJahr` | cull-cow revenue per year |
| `kalbVerkaufErloesEffektiv` | calf sales revenue |
| `vollkosten` | full costs |
| `vkGewinnbeitrag` | profit contribution (full-cost calculation) |
| `vkUnternehmerGewinn` | entrepreneur's profit (after imputed factor costs) |
| `vkDeckenderPreisErmittelt` | cost-covering milk price (text field) |

In a real response the relations were: `deckungsBeitrag1 = marktLeistung −
sumVarKosten`, and `deckungsBeitrag2 = deckungsBeitrag1 − grundFutterKostenGesamt`
(DB II additionally deducts the roughage costs). Use these to sanity-check.

To list all economic fields of a run:

```r
econ <- "deckungs|beitrag|preis|erloes|leistung|kosten|gewinn|mwst"
econ_results <- tab[grepl(econ, tab$field, ignore.case = TRUE) & !grepl("^param\\.", tab$field), ]
econ_inputs  <- tab[grepl(econ, tab$field, ignore.case = TRUE) &  grepl("^param\\.", tab$field), ]
nrow(econ_results); nrow(econ_inputs)   # a few hundred each: don't print, view them
View(econ_results)
View(econ_inputs)
```

(or type these words into the `View(tab)` search box).

**German → English glossary** for field names: Deckungsbeitrag = contribution
margin · Erlös = revenue · Leistung = output/revenue · Kosten = costs · Preis =
price · Gewinn = profit · Vollkosten (vk…) = full costs · MwSt = VAT ·
Futter = feed · Kraftfutter = concentrate · Grundfutter = roughage · Kalb/Kälber =
calf/calves · Altkuh = cull cow · Jungkuh/Kalbin = heifer · Tierarzt = vet ·
Besamung = insemination · Einstreu = bedding · BetrZeitraum = reference period ·
Ansatz = method/approach · ProKgMilch = per kg milk · ProJahr = per year.

#### 7.2 Setting the milk price (verified)

The milk price is **not a direct field** — it goes through `changes`, and it needs
**two** entries: the price itself and a switch that tells the server to use it.

```r
body <- list(
  changes = list(
    change("milchPreisCustom", 45),            # own milk price, ct/kg
    change("milchPreisErmittlungsAnsatz", 1)   # 1 = use milchPreisCustom
  )
)
cfg <- VerfahrensConfigMilchkuh$new()
cfg$fromJSONString(jsonlite::toJSON(body, auto_unbox = FALSE))
answer <- api$ComputeMilchkuhBerechChanges(cfg)

tab <- flatten_answer(answer)
tab[tab$field %in% c("param.milchPreisCustom", "param.milchPreisErmittlungsAnsatz",
                     "milchPreis", "milchErloes", "deckungsBeitrag1", "deckungsBeitrag2"), ]
```

Combine these two entries with any other inputs from Step 4/5 in the same
`changes` list.

What was verified (test with 60 ct/kg against the default):

- `milchPreisCustom` alone is stored (`param.milchPreisCustom = 60`) but **has no
  effect** — the server keeps using its standard price (default
  `milchPreisErmittlungsAnsatz = 2`). Only together with
  `milchPreisErmittlungsAnsatz = 1` does the price change.
- Sending `milchPreisCustom` as a direct field is **silently ignored**.
- **Check the result field `milchPreis`**, not `param.milchpreisKorrigiert` — the
  latter keeps showing the standard price even when the custom price is in use.
- Unit: **ct per kg milk**. Revenue rose by 12.27 ct × ~8 470 kg ≈ 1 039 €.
- The custom price is **used as entered — no fat/protein correction is applied**.
  The user must enter the price their dairy actually pays for their milk
  (including any fat/protein surcharges).

#### 7.3 How economic inputs are organised in `param`

Look at the default run's `param.…` fields; the economic inputs follow a few
patterns:

- **Prices per reference period** (`…ProBetrZeitraum`): a list of `{kz, value}`
  entries, one per Betrachtungszeitraum (period) — e.g.
  `param.milchPreisProBetrZeitraum` with `kz` 6, 9, 10. The active period is
  `param.betrZeitraumKz` (default 6 = "12 Monate", see `param.betrZeitraumText`);
  the value actually used shows up as `…ForCurBetrZeitraum`. Such list entries can
  be addressed positionally in `changes`, zero-based, like the slurry slots:
  `"milchPreisProBetrZeitraum[0].value"` (verified for the milk price: index 0 is
  the first list entry, i.e. `kz` 6). Prefer a `…Custom` + `…Ansatz` pair where one
  exists (like 7.2): it doesn't depend on the active period or the list order.
- **Switches** (`…Ansatz`, `…ErmittlungsAnsatz`, `…Kz`): choose *which* input the
  server uses (standard value vs. own value). If you set a value and the results
  don't move, look for such a switch with the same name prefix.
- **Scalar prices/costs**, e.g. `param.altKuhPreis`, `param.jungKuhPreis`,
  `param.kaelberPreisMaennl`, `param.kaelberPreisWeibl`, `param.dieselPreis`,
  `param.preisMat` (milk replacer); costs per cow such as
  `param.tierarztKostProBetrZeitraum`, `param.besamKostProBetrZeitraum`,
  `param.maschKostenProBetrZeitraum`, `param.wassKostenProBetrZeitraum`;
  per-feed price `preisProDtFmUsed` with `forFutterId` (Step 4.3c).
- **VAT** (`…Mwst`, `param.mwstSystemText`): by default figures are calculated
  "inkl. MwSt." (including VAT). How VAT is applied to a user-entered price is
  **not verified** — if it matters, compare one run with the web application.

**Only the milk price (7.2) is verified.** All other names above are real field
names from a response, but whether and how they can be set must be tested with
the routine in 7.4.

#### 7.4 Routine: find out whether (and how) an input can be set

Compare a run with a changed input against the default run and list every field
that differs:

```r
run <- function(body) {
  if (is.null(body$changes)) body$changes <- list()
  cfg <- VerfahrensConfigMilchkuh$new()
  cfg$fromJSONString(jsonlite::toJSON(body, auto_unbox = FALSE))
  flatten_answer(api$ComputeMilchkuhBerechChanges(cfg))
}

compare_runs <- function(tab_a, tab_b) {
  m <- merge(tab_a, tab_b, by = "field", all = TRUE, suffixes = c("_a", "_b"))
  m$value_a[is.na(m$value_a)] <- "<missing>"
  m$value_b[is.na(m$value_b)] <- "<missing>"
  m <- m[m$value_a != m$value_b & !grepl("timeStamp", m$field), ]
  m[order(grepl("^param\\.", m$field), m$field), ]   # results first, then inputs
}

base <- run(list())                                                  # default
test <- run(list(changes = list(change("tierarztKostProBetrZeitraum[0].value", 200))))
diffs <- compare_runs(base, test)
nrow(diffs)
View(diffs)
```

How to read the outcome:

1. **Nothing differs** → the input was ignored: wrong name, or it was sent as a
   direct field that doesn't exist. Find the exact name under `param.…` in `base`.
2. **Only the `param.…` value differs, results don't** → the value arrived but
   isn't used. Look for a switch (`…Ansatz` / `…Kz`) with the same prefix and set
   it too (exactly the milk-price case in 7.2).
3. **The `param.…` value and economic results differ** (e.g.
   `deckungsBeitrag1/2`) → the input works. Check the size of the change for
   plausibility (unit!).

Use a test value clearly different from the default, change **one** input at a
time, and keep the working `change(...)` lines in the user's script.
