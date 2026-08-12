# Paid Domain Research (default skill)

Name a public business website and get back what the business does, the keywords worth chasing, who it is really competing with, and three things to do next. This is the default path: an ordinary request such as "research example-business.com.au" runs one paid search straight away.

Best for: sizing up a prospect before a call, checking what a competitor ranks for, working out where your own site is losing ground.

## What it costs

Each run has a spending ceiling that you accept simply by asking for that depth:

| You ask for | Ceiling per run |
| --- | --- |
| a refresh | US$0.10 |
| nothing in particular (the default) | US$0.20 |
| deep research | US$0.50 |

Those are safety ceilings in this project, based on DataForSEO prices reviewed on 10 August 2026 — not a price promise from the provider. Set an account budget on the DataForSEO side as your final billing control.

The agent tells you the real cost once, at the end. It never retries a failed paid search on its own, so a failure costs nothing and never quietly doubles the bill.

## Before you start

Add your DataForSEO details once, in n8n:

1. Open <http://localhost:5678> and go to **Credentials → Create credential**.
2. Choose **HTTP Basic Auth**.
3. Name it exactly `DataForSEO API`.
4. Put your DataForSEO API login in **User** and the API password in **Password**.
5. Save, then open `53 - TOOL - start_paid_domain_research`, select that credential on each of the six **DataForSEO** nodes, save, and publish the workflow.

The full walkthrough, including what each search actually buys, is in [docs/PAID_DOMAIN_RESEARCH.md](../../docs/PAID_DOMAIN_RESEARCH.md).

Nothing is stored in this repository. The login lives in n8n's encrypted credential store inside the ignored `data/` folder.

## Without that credential

The skill still works. The paid search fails, nothing is charged, and the agent falls back to the free **Domain Research** skill, which reads the site's own public home page. It tells you plainly that the paid data was unavailable rather than pretending the search came back empty.

## Try it

```text
Research thermomix.com.au and give me practical SEO advice.
```

You should get: what the business does, the best keyword opportunities, competitors worth watching, three next steps, and a short note if any evidence is missing.

To force the free version instead:

```text
Do free research on thermomix.com.au — website only.
```

## What it will not do

- Ask whether you own the domain. A direct request is enough.
- Retry a failed paid search by itself.
- Invent a ranking, a search volume, or a competitor it did not find.
- Let a failed attempt overwrite the last good research it saved for that domain.
- Reach anything other than the six reviewed DataForSEO endpoints, the site's own home page, and the local chat app.

## Related

- [Domain Research](../domain-research/README.md) — the free website-only version and the saved-research memory.
