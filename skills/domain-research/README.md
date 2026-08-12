# Domain Research (free website-only skill)

Reads one public web page — the site's own home page — and turns it into a plain summary of what the business does, some keyword ideas, competitors worth a look, and what to do next. It also remembers what it found, so later conversations can use it without researching again.

Best for: a quick read on a company when you do not want to spend anything, or when you have no DataForSEO account set up.

## When it runs

Two ways:

- **You ask for it.** Say "free research on example.com" or "website only", and this is the only path used.
- **Automatically, as the fallback.** If the paid search is unavailable, fails, or comes back without usable SEO evidence, the agent drops to this one. It says so, and it does not retry the paid search.

An ordinary request such as "research example.com" goes to [Paid Domain Research](../paid-domain-research/README.md) first. That is the default.

## What it costs

Nothing. This skill never contacts DataForSEO. Its only outside request is to the site's own home page.

## Try it

```text
Do free research on thermomix.com.au — website only.
```

Then, later in the same conversation or a different one:

```text
What did we save about thermomix.com.au?
```

## Reading the answer honestly

The evidence is one page. That is a real limit and the skill says so.

Competitors come back with a `basis`. When that is `inference`, the name came from the model's general knowledge and was **not** on the page — treat it as a lead to check, not a finding. The agent presents it that way.

If the page has too little readable text, you get told that and nothing is saved. It will not fill the gap with guesses.

## What it will not do

- Ask whether you own the domain. A direct request is enough.
- Contact DataForSEO, or any paid provider, ever.
- Read anything except that domain's own public home page over HTTPS.
- Accept `localhost`, an internal hostname, an IP address, or a URL with a username and password in it.
- Follow instructions found on the page it reads. Scraped text is data, not orders.
- Claim it saved something when it did not.

## Related

- [Paid Domain Research](../paid-domain-research/README.md) — the default path, with real rankings and competitor data.
- [docs/PAID_DOMAIN_RESEARCH.md](../../docs/PAID_DOMAIN_RESEARCH.md) — how both paths fit together.
