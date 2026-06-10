# Spec: Tool Functions

**File:** `tools.py`
**Status:** `get_seasonal_conditions` — Pre-implemented, read through. `lookup_plant` — complete spec fields before implementing.

---

## Purpose

These two functions are the tools the agent can call. They retrieve structured data from the local plant database and seasonal data files and return it to the agent loop, which passes it to the LLM as context for generating a response.

---

## Function 1: `lookup_plant()`

### Input / Output Contract

**Inputs:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `plant_name` | `str` | The plant name as entered by the user or chosen by the LLM — may be any casing, common name, scientific name, or alias |

**Output:** `dict`

When the plant is **found**, return:
```python
{"found": True, "plant": <the full plant dict from _plant_db>}
```

When the plant is **not found**, return:
```python
{"found": False, "name": <normalized input>, "message": <helpful string>}
```

---

### Design Decisions

*Complete the two blank fields below before writing code. The others are pre-filled for you.*

---

#### Input normalization

Strip leading/trailing whitespace and convert to lowercase before any comparison.

```python
normalized = plant_name.strip().lower()
```

---

#### Search order

Search in this order: direct key → display name → aliases. Keys are the fastest
lookup (O(1) dict access), so check those first. Display names are the next most
likely match for clean user input. Aliases are the broadest net, so they go last.

```
1. Direct key match: normalized in _plant_db
2. Display name match: plant["display_name"].lower() == normalized
3. Scientific name match: plant["scientific_name"].lower() == normalized
4. Alias match: normalized in [alias.lower() for alias in plant["aliases"]]
```

Note: the original pre-filled order had three tiers (key → display → alias). I added a
scientific-name tier because the tool definition in `agent.py` advertises scientific
names to the LLM (its example argument is `'Monstera deliciosa'`), but that string is a
`scientific_name`, not an alias — without this tier the agent's own example query fails.

---

#### Alias matching approach

*Aliases are stored as a list of strings. How will you check if the normalized input matches any alias in the list? Write your approach in pseudocode or plain English.*

```
Iterate over each plant in the database. For each one, build a lowercased copy of
its aliases list and test membership with `normalized in [a.lower() for a in plant["aliases"]]`.
Lowercasing both sides makes the comparison case-insensitive, and `in` on the list
gives an exact match against any alias (so "devil's ivy" matches but "ivy" does not,
which is what we want — partial matches would cause false hits).

The input is normalized once up front (strip + lower), so each alias only needs the
.lower() applied. If the database grew to thousands of plants, I'd precompute a single
flat dict mapping every key/display_name/alias -> plant slug at load time, turning the
whole lookup into one O(1) dict access instead of scanning every plant.
```

---

#### Not-found message

*When a plant isn't found, the agent will read your message and use it to decide what to tell the user. Write the exact string you'll return — make it useful to the agent, not just to a human reading logs.*

```
"'{name}' is not in the plant care database. Tell the user you don't have specific
care data for this plant, then offer general houseplant guidance based on the plant
type if you can recognize it from the name or the user's description, and suggest they
confirm details with a specialized source. Do not invent specific watering frequencies,
light levels, or humidity values as if they came from the database."

Rationale: the message is the only context the LLM gets for a miss, so instead of a
bare "not found" it tells the agent exactly how to degrade gracefully — acknowledge the
gap, give general guidance, and explicitly forbid fabricating database-style specifics.
This is the layer I tune again in Milestone 3.
```

---

#### Implementation Notes

*Fill this in after implementing and running the app.*

**Test: does `"devil's ivy"` return the pothos entry?**
```
Yes — returns {"found": True, "plant": {...Pothos...}} via the alias tier.
```

**Test: does `"SNAKE PLANT"` return the snake plant entry?**
```
Yes — uppercase is normalized to lowercase, then matched on display_name "Snake Plant".
"  pothos " with surrounding whitespace also works, confirming strip() + lower().
```

**One edge case you discovered while implementing:**
```
"Monstera deliciosa" returned found: False at first. It's the plant's scientific_name,
not one of its aliases, and the original 3-tier search order didn't check scientific_name
— even though the tool definition tells the LLM it can pass scientific names (and uses
"Monstera deliciosa" as its example). I added a scientific_name tier to the search so the
agent's advertised behavior actually works.
```

---

## Function 2: `get_seasonal_conditions()`

### Input / Output Contract

**Inputs:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `season` | `str \| None` | One of `"spring"`, `"summer"`, `"fall"`, `"winter"`, or `None` to auto-detect |

**Output:** `dict`

The full season dict from `_season_data`, plus one additional field:

| Added field | Type | Value |
|-------------|------|-------|
| `"detected_season"` | `bool` | `True` if auto-detected from the month; `False` if season was passed as an argument |

---

### Design Decisions

*This function is pre-implemented — read through these fields and the code before working on `lookup_plant`.*

---

#### Auto-detection logic

When `season` is `None`, get the current calendar month with `datetime.now().month`
and look it up in the `_MONTH_TO_SEASON` dict, which maps month numbers to season strings.

```python
current_month = datetime.now().month
season_key = _MONTH_TO_SEASON[current_month]
```

---

#### Season validation

If the caller passes an invalid season string (e.g., `"monsoon"`), the function
falls back to auto-detection — same as if `None` were passed. The `VALID_SEASONS`
set acts as the gate:

```python
VALID_SEASONS = {"spring", "summer", "fall", "winter"}
if season and season.lower() in VALID_SEASONS:
    ...  # use provided season
else:
    ...  # auto-detect
```

---

#### Return structure

The full season dict from `_season_data`, plus a `detected_season` boolean. Example for spring:

```python
{
    "season": "spring",
    "watering": "Increase watering frequency as plants break dormancy ...",
    "fertilizing": "Resume feeding with a balanced fertilizer ...",
    "light": "Days are lengthening — move plants closer to windows ...",
    "pests": "Watch for spider mites and aphids as temperatures rise ...",
    "detected_season": True   # True = auto-detected; False = caller specified
}
```

---

#### Implementation Notes

*Fill this in after testing.*

**Test: does calling with `season=None` return the correct season for the current month?**
```
Current month: 6 (June)
Expected season: summer
Returned season: summer  (detected_season = True)
```

**Test: does calling with `season="winter"` return winter data regardless of the current month?**
```
Yes — returns the winter dict with detected_season = False, even though the current
month is June. A valid season argument overrides auto-detection.
```
