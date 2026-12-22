# Rada Mastermind

**English** · [Polski](README.pl.md)

You have a hard decision and you only see it from one side. This Claude plugin picks 3-6 advisors who think differently from you and from each other, and runs the conversation. At the end each one votes, and you see where they disagree and what matters most. You decide.

It replies in the language you write in.

## Install

**In the browser or the Claude app:** open [claude.ai/customize/plugins](https://claude.ai/customize/plugins), choose **Add > Add marketplace**, paste `https://github.com/lukaszpa01/rada-mastermind`, then add the plugin.

**In Claude Code:**

```
/plugin install rada-mastermind --marketplace lukaszpa01/rada-mastermind
```

Older Claude Code: run `claude plugin marketplace add lukaszpa01/rada-mastermind`, then `claude plugin install rada-mastermind@rada-mastermind`.

## Try these three

```
/rada-mastermind:mastermind Should I raise prices by 20% for existing clients?
```

```
/rada-mastermind:mastermind premortem: I'm opening a second location in March
```

```
/rada-mastermind:mastermind one-on-one with Seneca: I never have enough time
```

A plain sentence works too: "give me other perspectives on this".

## Who is on the board

- **21 historical figures**, such as Marcus Aurelius, Seneca and Benjamin Franklin.
- **22 archetypes**, such as the Risk Skeptic, the Crisis Negotiator and the Offer Builder. Most are modelled on the public work of a known person. You can call them by that name, and each reply is labelled "in the style of".
- **4 roles**: Devil's Advocate, Skeptical Investor, Your Customer, You in 10 Years.

Missing someone? `/rada-mastermind:mentor` builds a new advisor and shows it to you before saving.

## Your files

- It works without any setup. Nothing is saved without your consent.
- With your consent it saves session summaries and short notes to your own profile, as local files you can edit or delete.
- `/rada-mastermind:panel` shows your saved sessions and open advice on one page.
- We collect no data and run no server. Details: [PRIVACY.md](PRIVACY.md).

## Important

This is an AI simulation. What the advisors say is generated: modelled perspectives, not quotes. They are based on publicly known work. The people named here, their estates, publishers and companies took no part in this plugin, did not authorize it and do not endorse it. This is not legal, tax, investment, medical or psychological advice.

For adults. If you are in danger or in crisis, call your local emergency number (112 in the EU, 911 in the US).

## Help

Bugs and questions: [Issues](https://github.com/lukaszpa01/rada-mastermind/issues). Objections, privacy and security: kontakt@autonomia.life. License: [MIT](LICENSE). Names and trademarks: [NOTICE.md](NOTICE.md).

Made by [Autonomia.life](https://autonomia.life). Not affiliated with Anthropic.
