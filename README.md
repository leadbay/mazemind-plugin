# Leadbay

Leadbay finds B2B prospects: companies that look like your best customers, each criterion checked against a public
source with its date, and the person to write to there. Today it holds mainly French companies: their people and job titles, offerings, certifications such as Qualiopi or RGE, and
the tools they use.

## Install

In the Claude app or Cowork: Customize, Plugins, search for Leadbay. In Claude Code:

```
/plugin install mazemind --marketplace leadbay/mazemind-plugin
```

## What the plugin adds

| Part | What it does |
|---|---|
| The Leadbay connector (`.mcp.json`) | connects your assistant to `https://mcp.madmax.leadbay.app/claude`. You sign in once with Google, Microsoft, GitHub or an email code. |
| The `leadbay` skill | tells your assistant which tool answers which task: `find_companies` for companies that fit your criteria, `find_people` for who holds a role and their email or phone, `lookup_company` for one named company, `qualify_companies` to judge a list you have, `my_credits` for what is left, `save_facts` to return what a web search found, `tour` for a first walk-through. |
| The `daily-prospecting` skill | sets up a morning list of new companies that fit who you sell to, each with the person who decides there. |

The plugin runs no code on your machine and has no hooks.

## How to use it

Ask what you would ask anyway. For example:

- "Find Qualiopi-certified training organisations in Lyon, with the director's email at each."
- "Find independent plumbing contractors in Austin, Texas, with 5 to 50 employees, and the owner's email."
- "Tell me about Pennylane: what it does, how big it is and who runs it."
- "I just connected Leadbay. What can it do for me?"

## What it sends, and where

The plugin itself sends nothing: your assistant calls Leadbay's server, `mcp.madmax.leadbay.app`, through the connector.
Leadbay keeps its usage records with its analytics provider, PostHog, in the EU. The `daily-prospecting` skill also
has your assistant read the French company registry, `recherche-entreprises.api.gouv.fr`, with its own web tool.

- **Your requests.** Each tool call carries what the assistant is looking for. With each call, Leadbay records the
  request, the call's arguments and the start of its answer, with keys, card numbers, email
  addresses and phone numbers removed, to learn which requests its answers serve. To stop it, ask your assistant to "stop sharing usage with Leadbay": the `telemetry`
  tool turns it off for every connection of your account. Leadbay never shows another user what you asked.
- **The tour.** Leadbay records on your account that you saw or hid the tour, so it is not offered again.
- **What your assistant saves.** `save_facts` sends public facts read on public pages, each with its page and date.
  They become visible to every Leadbay user. Nothing you did or plan, and nothing private, is accepted.
- **The people in Leadbay's results.** Leadbay shows people at companies with their public professional facts and, when
  a user asks, their work email or phone. Sources: public web pages (company sites, press, public registers, public
  profiles) found through Exa, company registries, and the contact providers Treg and FullEnrich; each fact keeps its
  source and date. Legal basis: legitimate interest (GDPR Article 6(1)(f)); in the US, information lawfully made public.
  A listed person can see, correct or remove what Leadbay holds about them, with no reason needed, by writing to
  contact@leadbay.ai.

Details: [privacy policy](https://leadbay.ai/privacy-policy) and [terms](https://leadbay.ai/terms-of-use).

## Support

- Questions and problems: open an issue on [this repository](https://github.com/leadbay/mazemind-plugin/issues).
- Personal data, correction or removal, security and abuse: contact@leadbay.ai (data protection officer: dpo@leadbay.ai)
