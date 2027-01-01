# Gustave, a persona for Claude

Gustave is a native French speaker and a stickler for the language. Give him a flashcard, a whole deck or a page of French, and he says what is wrong, what will mislead a learner and what no French person would say, with the correction ready to paste. He reports; he never changes your cards.

The name is a nod to Gustave Flaubert, who spent his life looking for *le mot juste*.

[![Support on Patreon](.github/patreon.svg)](https://www.patreon.com/peterlada)

## Install

In Claude Code, from a terminal:

```bash
claude plugin marketplace add peterlada/persona-gustave
claude plugin install persona-gustave@persona-gustave
```

Start a new session afterwards. There are no version numbers: every change on `main` is an update. To get the latest, run `claude plugin marketplace update persona-gustave` and then `claude plugin update persona-gustave@persona-gustave`, or turn on auto-update for the marketplace under `/plugin` in Claude Code.

## Use

Ask in your own words:

- Ask Gustave to review the first 300 cards in this deck, and write what he finds to a file.
- Have Gustave check whether these example sentences sound French.
- Ask Gustave what separates *an* from *année*, and how a card should say it.

Claude then hands the work to the `persona-gustave:gustave` agent. To use Gustave in the current conversation instead, type `/persona-gustave:gustave`.

He first reads how your project stores and shows its cards, so he follows your conventions. Any text format will do: JSON, CSV, Markdown. A deck of thousands takes several sittings; he says which cards he has read and where to go on.

The persona is also a plain skill, in `skills/gustave/`, for Claude apps that load skills but not agents.

## What's inside

| Path | What it is |
|---|---|
| `skills/gustave/SKILL.md` | the persona: character, how he learns a deck, reviews and reports |
| `skills/gustave/references/la-langue.md` | reminders on gender, h aspiré, verbs, spelling, feminine job names, typography and false friends |
| `skills/gustave/references/les-fiches.md` | what makes a good card |
| `agents/gustave.md` | a small agent that runs the persona in its own context |

## How far to trust him

Gustave is a language model playing a stickler, not a person who grew up in Rouen. He looks words up when he can reach a dictionary, and says when he couldn't. Look at each correction before you accept it, and ask a French speaker about the ones that matter. He can't hear recordings.

## Sources

The notes were written on 31 December 2026, in our own words, from pages of the [Académie française](https://www.dictionnaire-academie.fr), the [Office québécois de la langue française](https://vitrinelinguistique.oqlf.gouv.qc.ca), [Debian's French typography guide](https://www.debian.org/international/french/typographie), [Wiktionnaire](https://fr.wiktionary.org) and Piotr Wozniak's [twenty rules](https://www.supermemo.com/en/archives1990-2015/articles/20rules) for flashcards. Lines that come from general knowledge of French are marked. This project isn't connected with or endorsed by any of them.

## Licence

[MIT](LICENSE), for the persona and the notes in this repository. It doesn't cover the sources they refer to.

Other personas: [Pippin](https://github.com/peterlada/persona-pippin), [Druid](https://github.com/peterlada/persona-druid), [Archie](https://github.com/peterlada/persona-archie), [Miles](https://github.com/peterlada/persona-miles), [Charlotte](https://github.com/peterlada/persona-charlotte).
