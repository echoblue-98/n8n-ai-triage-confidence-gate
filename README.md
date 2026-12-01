# AI Triage with a Confidence Gate (n8n + Gemini)

An n8n workflow that reads incoming requests, uses an LLM to categorize and prioritize them, and **only acts on its own when it's confident**. Anything uncertain is routed to a person instead of guessed.

> Most AI sounds confident. This workflow is honest about how confident it should be.

## How it works

```
Form submission → LLM triage → Parse answer → Confidence Gate
                                                ├── ≥ 0.7 → Auto-Route (assigned to the category's team)
                                                └── < 0.7 → Flag for Human Review (with the AI's reason)
```

1. **Form Trigger** collects a name, email and free-text request.
2. **LLM step (Google Gemini)** returns strict JSON: `category`, `priority`, `suggested_reply`, `confidence` (0–1) and a one-sentence `reason`. The prompt tells the model to score vague or ambiguous requests below 0.7.
3. **Parse AI Answer (Code node)** turns the model's text into typed fields and keeps the original request details with it.
4. **Confidence Gate (If node)** checks `confidence >= 0.7`.
5. **Auto-Route** tags confident results with the team to send them to. **Flag for Human Review** keeps the model's reason so a reviewer knows why it was unsure.

## Test results

| Request | Confidence | Route |
|---|---|---|
| "My laptop won't connect to the office VPN since this morning and I have a client call at 2 PM." | 0.95 | Auto-routed to IT, High priority |
| "Something's not working right and it's kind of urgent. Can someone look at it?" | 0.3 | Flagged for human review |

## What testing caught (and how it was fixed)

- **Retired model:** the default Gemini model was no longer available. Switched to a current one.
- **Service unavailable:** added *Retry On Fail* (3 tries, 5 seconds apart) to the LLM step.
- **Unreadable response format:** the newest model returned a format the chain node couldn't parse. Switched to a lighter, stable model (`flash-lite`) that fits the job.
- **Gate passed everything:** the threshold was set to `0` instead of `0.7`, so even a 0.3 request was auto-routed. Testing a deliberately vague request exposed it.

## Run it yourself

1. Install Node.js, then run `npx n8n` and open `http://localhost:5678`.
2. Import `ai-triage-confidence-gate.json` (Workflows → Import from file).
3. Add your own Google Gemini API credential (free key from Google AI Studio). No keys are included in this repo.
4. Click **Execute workflow** and submit the form.

## Next steps

- Log every decision to a sheet for review
- Send human-review items to Slack
- A small labeled test set to measure how often the gate routes correctly

---

Built by **Malu Omeonga Jr.**, founder of EchoWorks AI. I build AI systems that show their work: confidence labeled, sources traced, and humans in the loop when the answer isn't certain.
