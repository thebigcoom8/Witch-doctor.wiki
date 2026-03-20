# Witch Doctor

Witch Doctor is an open source harm reduction assistant powered by a retrieval-augmented knowledge base. It's built to give real, non-judgmental answers about substances, DIY HRT, and related topics — no shame, no lectures, just information.

No logs. Anonymous usage only. Built in the open so anyone can verify what it does and doesn't do.

There will be no chat logs, all usage of this bot is exclusively anonymous. The Witch Doctor is built in the open so all users may verify what it does and doesn't do.

---

## Current Status

**v0 — Active development**

- [x] Repo structure defined
- [x] Schema locked
- [x] System prompt v2 written and tested
- [ ] TripSit API scraper
- [ ] PubChem integration
- [ ] diyhrt.wiki scrape
- [ ] RAG pipeline
- [ ] Bot interface

---

## Roadmap

**v1 scope:**
- Substances & interactions
- DIY HRT
- Overdose response

**Next Steps:**
- Withdrawal
- Body modification
- Sexual health
- Mental health & substances

---

## Contributing

All contributions welcome. A few ways to help:

- **Prompt engineering** — refine and stress test the system prompt, write edge case tests, improve tone and handling for specific scenarios. If you have experience writing or testing AI system prompts — especially around harm reduction, crisis handling, or sensitive topics — we especially want to hear from you.
- **Data** — help source, clean, or validate harm reduction data
- **Code** — scrapers, pipeline tools, bot interface, RAG pipeline
- **Research** — identify gaps in the knowledge base, suggest trusted sources

Check `CONTRIBUTING.md` before opening a PR.

---

## Sources

Data is pulled from trusted harm reduction sources including:
- [[TripSit](https://tripsit.me/)](https://tripsit.me)
- [[PubChem](https://pubchem.ncbi.nlm.nih.gov/)](https://pubchem.ncbi.nlm.nih.gov)
- [[diyhrt.wiki](https://diyhrt.wiki/)](https://diyhrt.wiki)

Scraping is done politely — rate limited, non-intrusive, respects robots.txt.

---

## Why this exists

People deserve access to accurate harm reduction information without shame or judgment. Witch Doctor exists to provide that — openly, honestly, and without an agenda.

For technical details on how it works, see the [[Wiki technical]] page.