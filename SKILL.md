---
name: travel-planner
description: Build a complete trip plan — day-by-day itinerary, budget breakdown, and practical recommendations (flights, hotels, food, activities) — grounded in real, current web and places data rather than generic knowledge. Use this skill whenever the user explicitly asks to plan a trip, build an itinerary, create a route/marşrut, or organize travel for a specific destination and date range (e.g. "plan a trip to X", "seyahət planla", "marşrut qur", "help me plan N days in X"). Do NOT trigger for a single factual travel question ("what's the weather in X", "do I need a visa for X") that isn't asking for a full plan.
---

# Travel Planner

Builds a full trip plan for a user: a day-by-day itinerary, a budget breakdown, and
practical tips — all grounded in real, current data (places, prices, local
conditions) rather than generic pre-trained knowledge, since prices, opening hours,
and travel advisories change constantly.

## When this skill applies

Trigger on an explicit request to plan a trip or build an itinerary/route for a
named destination: "plan my trip to Tbilisi", "5 günlük İstanbul marşrutu qur",
"help me plan a week in Japan with a $2000 budget".

Do not trigger for single, narrow factual questions about travel (e.g. "what's
the capital of Georgia", "do I need a visa for Georgia") — just answer those
directly.

## Workflow

### Step 1 — Gather the essentials

Before researching, make sure you have (ask only for what's missing, in the
user's own language, using `ask_user_input_v0` for up to 3 short questions
where helpful):

1. **Destination(s)** — city/country, and whether it's a single base or multi-city.
2. **Dates or trip length** — exact dates if known, otherwise number of days and
   rough season.
3. **Number of travelers** and any constraints (kids, accessibility, dietary).
4. **Budget** — a total figure or per-day figure, and currency. If the user has
   no idea, ask whether they want "budget / mid-range / comfortable" as a proxy.
5. **Interests / pace** — e.g. food, history, nature, nightlife, shopping;
   relaxed vs. packed schedule.

Don't block on perfect information — reasonable defaults plus one stated
assumption is better than a long interview. Only ask what materially changes
the plan.

### Step 2 — Research with real data (don't rely on memory)

Prices, hours, and availability go stale fast — always look them up:

- Use `places_search` to find real, named attractions, restaurants, and
  neighborhoods in the destination that match the stated interests. Feed the
  results straight into `places_map_display_v0` (or `itinerary_display_v0` /
  `places_list_display_v0`, whichever fits — see Step 4) so the user sees real
  places, not invented ones.
- Use `web_search` (and `web_fetch` for specific pages) for:
  - Current flight price ranges and typical routes for the traveler's likely
    origin (ask the origin city if not given and flights matter to the budget).
  - Typical hotel/lodging price bands for the dates and area.
  - Seasonal notes: weather, local events/holidays that affect prices or
    crowding, visa/entry requirements, currency and typical daily costs.
- Scale the number of searches to trip complexity: a short weekend city break
  needs only a few searches; a multi-city, multi-week trip needs research per
  city/leg.
- Never invent specific prices, opening hours, or named venues — if a search
  doesn't confirm it, speak in ranges or say it needs checking closer to the
  trip.

### Step 3 — Build the budget breakdown

Produce a clear per-category estimate (flights, lodging, food, activities,
local transport, buffer/misc) that sums to roughly the stated budget — or, if
the destination/dates make that budget unrealistic, say so plainly and show
what it would actually take, with cheaper alternatives (shoulder season,
different lodging type, fewer flights) rather than silently blowing past it.
A simple table in the chat reply is enough; don't make a spreadsheet file
unless the user asks for one.

### Step 4 — Build the day-by-day itinerary

- For a multi-day plan, use `itinerary_display_v0` with one tab per day and
  named, time-ordered stops drawn from the Step 2 research — this is the
  expected default output format for this skill (chat cards, not a file).
- If stop locations and relative geography matter (walking routes, which
  things are near each other), follow with `places_map_display_v0` using the
  `place_id`s from `places_search`.
- Keep pacing realistic: factor in travel time between stops, meal times, and
  at least some unscheduled buffer — don't cram the day edge-to-edge unless
  the user asked for a packed schedule.
- Respect interests and constraints gathered in Step 1 (e.g. skip
  nightlife-heavy stops for a family trip, prioritize accessible venues if
  flagged).

### Step 5 — Practical tips

Close with a short, concrete tips section sourced from Step 2 research:
entry/visa requirements, currency and rough daily cash needs, local
transport options, safety or health notes, and 1–2 insider tips (e.g. best
time to visit a popular spot to skip lines). Keep this tight — a handful of
bullets, not an essay.

## Output format

Default output is conversational: itinerary card(s) + map (where useful) +
a short budget table + a tips list, all inline in the chat. Only produce a
downloadable file (e.g. a Word doc or PDF itinerary) if the user explicitly
asks to save, download, or share the plan outside the chat — then follow the
docx/pdf skill as appropriate instead of building the file by hand.

## Notes

- If the user's budget, dates, or destination are mutually unrealistic (e.g.
  flights alone exceed the stated budget), say so directly before building a
  plan that quietly ignores the constraint.
- If the user only wants part of this (e.g. "just the budget" or "just
  suggest 3 restaurants"), do that part well rather than forcing the full
  workflow.
