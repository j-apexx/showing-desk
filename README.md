# ShowingDesk: Take-Home Assignment

**Stack:** React · Python (FastAPI) · PostgreSQL · an LLM provider of your choice
**Time budget:** about 6–8 hours of focused work. Please submit within 24 hours of receiving this.
**AI coding assistants are allowed.** Say in your README which ones you used and how.

---

## Getting started

```bash
git clone <this repo> && cd <repo>
cp .env.example .env          # fill in your LLM settings
docker compose up -d db       # PostgreSQL 16 on localhost:5432
```

Build your backend and frontend in this repository: add folders such as `backend/` and `frontend/`, and add your services to `docker-compose.yml`.

## 1. Background

Harborline Realty is a fictional Brooklyn brokerage with 6 agents and 15 listings. Buyers ask for showings by email, SMS and a web form, always in free text:

> Hi, I'd love to see the 3-bed on Maple Ave sometime Thursday after 4, or Saturday morning. My wife only speaks Spanish so the agent needs to speak Spanish too.

Today a coordinator reads every message by hand. They work out which property the buyer means, check every agent's calendar and book a slot. This is slow and error-prone.

Your job is to build **ShowingDesk**. It does most of this work, and the coordinator only reviews and confirms.

## 2. The flow

1. A showing request arrives: a free-text message, the buyer's name and a contact.
2. An **LLM extracts structured data**: which listing, the buyer's preferred time windows, language needs, and anything else relevant.
3. **Your scheduler** finds valid (agent, time) slots that satisfy the business rules in section 4. It returns **up to 3 ranked proposals**, each with a short explanation a person can read.
4. If the message is ambiguous or can't be served, the system says so instead of guessing. It returns either a clarifying question for the buyer or a reason the request can't be scheduled.
5. The coordinator reviews the result in the UI. They can **correct the extracted data**, which re-runs scheduling, and **confirm** a slot, which creates an appointment.

A core part of this exercise is deciding which parts belong to the LLM and which belong to ordinary code. Explain your choice in the README.

## 3. What you're given

| File | Contents |
|---|---|
| `docker-compose.yml` | PostgreSQL 16. Add your own services. |
| `data/seed.json` | Agents, listings and existing appointments |
| `data/sample_requests.json` | 8 example buyer messages. We will also test with messages you haven't seen. |
| `.env.example` | Environment variables your app should support |

You design the database schema. Load `seed.json` with a migration or a seed script. Keep the seed IDs (`A1`, `L01`, `P001`, …) as the public identifiers in your API.

### Seed data reference

- **Agent:**
  - `languages`: ISO 639-1 codes
  - `service_zips`
  - `working_hours`: per weekday, in local time; `null` means a day off
  - `max_showings_per_day`
- **Listing:**
  - `listing_agent_id`, `zip`, `neighborhood`, `property_type`, `beds`, `baths`, `price`
  - `status`: `active` or `pending`
  - `showing_duration_minutes`
  - `showing_windows`: `null` means no restriction beyond the agent's hours. Otherwise it is a list of `{days, start, end}` in local time, for example for tenant-occupied homes.
- **Appointment:** `agent_id`, `listing_id`, `start`, `end` (ISO 8601 with offset)

## 4. Scheduling rules

All local times are `America/New_York`. A proposed slot is **valid only if all of these hold**:

1. **Active listing.** `pending` listings can't be shown.
2. **Eligible agent.** The agent is the listing agent, or the listing's zip is in the agent's `service_zips`.
3. **Language.** If the buyer *requires* a language, the agent must speak it.
4. **Duration.** The slot lasts the listing's `showing_duration_minutes` and starts on a 15-minute boundary (:00, :15, :30 or :45).
5. **Agent hours.** The whole slot is inside the agent's working hours for that day.
6. **Listing windows.** If the listing has `showing_windows`, the whole slot is inside one of them.
7. **No double booking, with a travel buffer.** The slot doesn't overlap any of the agent's appointments. It also leaves a gap before and after each of the agent's other appointments that day: at least **15 min** if that appointment is in the same zip, **30 min** if it is in a different zip.
8. **One showing at a time per listing.** The slot doesn't overlap any other appointment at the same listing.
9. **Daily cap.** The agent has fewer than `max_showings_per_day` appointments that calendar day. Earlier appointments today count.
10. **Time horizon.** The start is at least *now* + 60 minutes and less than *now* + 14 days.

**Buyer time words** mean:
- morning: 08:00–12:00
- afternoon: 12:00–17:00
- evening: 17:00–21:00

A proposed slot must fit entirely inside the window the buyer asked for. If the buyer gives no time, any valid time in the horizon is fine.

**Ranking.** If the listing agent has a valid slot, the top proposal should be with the listing agent. Beyond that, use your judgment to make the 3 options useful to a buyer. For example, avoid offering the same slot shifted by 15 minutes three times. Explain your ranking in the README.

## 5. Clock

Read the current time from a single clock that can be swapped out. If the `APP_NOW` environment variable is set (for example `2027-01-11T09:00:00-05:00`), use it as "now" everywhere: relative dates, the horizon, and the LLM prompt.

**We will evaluate with `APP_NOW=2027-01-11T09:00:00-05:00`**, the Monday the seed data is built around.

## 6. API contract

We run automated checks against these endpoints, so please keep the paths and field names. You may add more.

### `POST /showing-requests`

```json
{ "buyer_name": "Carlos Ramirez", "contact": "carlos@example.com", "message": "Hi, I'd love to see…" }
```

Response `201`:

```json
{
  "id": "…",
  "status": "proposed",
  "extraction": { "…": "your structured extraction, any shape" },
  "clarification_question": null,
  "reason": null,
  "proposed_slots": [
    {
      "agent_id": "A2",
      "listing_id": "L01",
      "start": "2027-01-16T11:00:00-05:00",
      "end": "2027-01-16T11:45:00-05:00",
      "explanation": "Miguel is the listing agent and speaks Spanish; first open Saturday-morning slot."
    }
  ]
}
```

`status` is one of:
- `proposed`: there are 1–3 `proposed_slots`.
- `needs_clarification`: `clarification_question` is set and `proposed_slots` is empty.
- `unschedulable`: `reason` is set and `proposed_slots` is empty.

### Other endpoints

| Method and path | Behavior |
|---|---|
| `GET /showing-requests` | List of requests, newest first |
| `GET /showing-requests/{id}` | Same shape as above |
| `PATCH /showing-requests/{id}/extraction` | The body is the corrected extraction, in your own shape. Re-runs scheduling and returns the updated request. |
| `POST /showing-requests/{id}/confirm` | Body `{ "slot_index": 0 }`. Creates the appointment and returns `201`. Returns **`409`** if the slot is no longer valid, for example because someone else booked it. **Two concurrent confirmations for conflicting slots must never both succeed.** |
| `GET /agents/{agent_id}/schedule?date=YYYY-MM-DD` | `{ "agent_id": "A2", "date": "2027-01-16", "appointments": [ { "id", "listing_id", "start", "end" } ] }` |
| `GET /agents`, `GET /listings` | For the UI |

All datetimes in responses are ISO 8601 with an offset.

## 7. LLM requirements

- **Free LLM APIs are fine; you don't need to pay for anything.** Options with a free tier include:
  - the Google Gemini API, with a key from Google AI Studio
  - Groq
  - OpenRouter models whose ID ends in `:free`
  - a local model through Ollama

  Free tiers and their limits change often, so check the provider's current terms. A paid key you already have is fine too. **We grade your design around the model, not the model's raw quality.**
- **We must be able to run your app with our own key.** Configure the provider, model and key with environment variables, and name the provider and model you used in your README. Never commit keys.
- **Recommended:** call an OpenAI-compatible chat-completions endpoint configured by `LLM_BASE_URL`, `LLM_API_KEY` and `LLM_MODEL`. Most free providers offer one, so anyone can switch providers by changing only environment variables.
- **Rate limits:** free tiers have tight request limits. Handle `429` responses and timeouts with a retry and backoff, then a clear error state on the request. Don't crash. Avoid unnecessary LLM calls per request.
- **Structured output:** use tool/function calling or JSON-schema mode where the model supports it; otherwise ask for JSON. Either way, **validate the result** (for example with Pydantic) and handle malformed output. Smaller free models get this wrong more often.
- **Untrusted input:** treat the buyer's message as untrusted. A message must not be able to make the system do anything outside the normal flow.
- **Fake for testing:** put the LLM behind an interface, so tests and local development can run with a fake and no network access.
- **Debugging:** store the raw LLM input and output for each request, so someone can debug a bad extraction.
- **Data:** all seed data is fictional, so free tiers that log prompts are acceptable for this task.

## 8. Frontend (React)

- **Inbox:** a form to submit a new request, and a list of requests with their status.
- **Request detail:**
  - the extraction as an editable form
  - the proposals with their explanations, and a confirm button
  - the clarification question or reason when there are no proposals
- **Agent day view:** pick an agent and a date to see their appointments on a simple timeline. A calendar library is optional.

Plain styling is fine. Handle loading, empty and error states.

## 9. Priorities

You probably won't finish everything. Work in this order:

| Must have | Should have | Bonus |
|---|---|---|
| LLM extraction, scheduler, `POST /showing-requests`, confirm, basic UI, scheduler tests | Editing the extraction and re-running scheduling, safe concurrent confirms, agent day view | One message asking about several listings, streaming responses, an LLM-drafted confirmation message to the buyer, a script that runs all sample requests and reports the results |

## 10. Deliverables

- Your own Git repository, started from this one. Please commit as you go; the history helps us.
  - Share it as a **private** repo (we'll tell you who to give access to) or as a zip.
  - **Don't open a pull request against this repository, and don't publish a public fork.** Other candidates could see your work.
- The app runs with `docker compose up` (preferred) or at most 3 documented commands, starting from an **empty** database.
- Tests: unit tests for the scheduling rules, plus at least one API test that uses the fake LLM.
- Your own `README.md` (first rename this brief to `TASK.md` so it stays in your repo), covering:
  - setup steps, including **which LLM provider and model you used and which environment variables to set**. We will run your app with our own free-tier key.
  - architecture
  - **how you split work between the LLM and code, and why**
  - key trade-offs and assumptions
  - what you would do with another week
  - which AI tools you used

## 11. How we evaluate

We look at:
- correctness of the scheduling rules
- quality of the LLM integration
- data model and API design
- the frontend
- tests
- the README and your judgment

We run your app against the sample requests plus others you haven't seen. Strong submissions go to a short follow-up call, where you walk us through your code and make a small change live.

If something is unclear, make a reasonable assumption, write it down in your README, and keep going.
