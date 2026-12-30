<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Antes de publicar and the line: The AI reviews the campaign, flags what blocks publication and delivers the corrected copy. On the right, Chocolat the bear, sitting on a yellow background">
</picture>

# Antes de publicar: campaign review

**Put your campaign through a review before you publish. The AI flags what blocks publication, identifies what depends on substantiation and delivers the corrected copy.**

[Versão em português](README.md)

> **Language note.** The name means "before publishing". The skill is written in Brazilian Portuguese and replies in the language you write in. It was tested only in Portuguese and covers only Brazilian rules.

The review serves the people who approve advertising: marketing teams, agencies, social media professionals, business owners and influencers. The AI analyzes the post, the email, the page and the brief together, orders the problems by severity and cites the applicable Brazilian rule, from CONAR (the advertising self-regulation council) or the Consumer Defense Code (CDC).

It takes the form of a skill, a package of instructions that guides an AI agent through a method.

> **The result is an alert and does not replace legal advice.** The skill never declares a campaign approved. The most favorable conclusion is "I found nothing that must stop", with the list of what was not analyzed.

## The four levels

| Level | Meaning | Consequence |
|---|---|---|
| **Trava** (stop) | The problem is evident, and no document can support the sentence | The piece cannot be published as it stands |
| **Falta prova** (proof missing) | The claim may be true, but it has not been substantiated | The piece depends on the document or on removing the sentence |
| **Corrige** (fix) | There is an error or an ambiguity that is quick to resolve | The piece is published after the adjustment |
| **Comentário** (comment) | The piece works and can improve | The decision is yours |

One question sets the severity: **what does deleting the post not undo?** Examples are a completed purchase, a promised offer, a sent email and an exposed child.

## What the review examines

1. **Claims:** measurable statements without substantiation.
2. **Offer:** price, "was/now" pricing, free items, installments, deadlines and prize draws.
3. **Advertising disclosure:** whether the audience recognizes at once that the content is advertising.
4. **People:** children, health, fear, discrimination and use of someone's image.
5. **Third parties:** comparison with competitors and use of other people's content.
6. **Sector:** alcohol, health, food, credit, courses, real estate and others.
7. **Brand and campaign as a whole:** contradictions between the pieces or with the brand's rules.

The rules were read in their original text on 29 December 2026 and include recent changes: the September 2026 ordinance on the disclosure of sponsored content, the provisional measure that banned betting ads and the reform of CONAR's sustainability rules. Rules that we could not read that way, such as those from Anvisa (health), the Central Bank and CVM (securities), were not included. In those cases, the skill says so and recommends consulting the source. The list is in [regras.md](skills/antes-de-publicar/references/regras.md) (in Portuguese).

## Example

> **Post:** "The tastiest tea in Brazil, now 30% OFF on the site. Only until Sunday, 11 January!"
>
> **Email:** "Free shipping to all of Brazil. 25% off the whole site until Saturday, 10 January." In the footer: "for orders above R$ 149 in the South and Southeast."
>
> **Stop · shipping.** The footer contradicts the promise.
> **Stop · offer.** There are two discounts and two deadlines, and the customer can demand what they read. In 2027, 10 January is a Sunday.
> **"The tastiest tea in Brazil" can stay:** it is obvious exaggeration.

The full reviews, in Portuguese:

- [A campaign with four pieces](skills/antes-de-publicar/exemplos/campanha-inteira.md), with an influencer, a promotion and an environmental claim
- [An ad with no problems](skills/antes-de-publicar/exemplos/peca-limpa.md), where the conclusion is "good to go"

## How to use it

Send the pieces and adapt one of these requests:

- "Can I publish this? [pieces]"
- "Review this campaign before it goes out: [post, email, page]"
- "Is anything wrong with this influencer brief? [brief]"
- "Is this promotion right? [copy, regular price and rules]"

Give the context: the regular price, how long the offer is valid, who is paid to speak and what proof exists. Before you send the material, remove client names and confidential information.

If there is a `MARCA.md` file, with the brand's rules on voice, messages, proof and prohibitions, the review uses it and cites the code of each rule. The skill that creates this file is [Kanon](https://github.com/diegodcisaac/kanon). Without it, the review considers only what you provided.

## Test results

A good AI model finds most of the problems without the skill. In blind readings, the two tied: the skill was preferred in 7 of 14, over the last two rounds. In an earlier round, it lost 11 of 12, and the output was redesigned.

The skill adds a consistent response format: serious problems at the top, the Brazilian rule beside each one and brackets around whatever nobody confirmed. The AI without the skill sometimes researches the subject of the campaign in greater depth. The sample is small, and the judges were also AI. The full record is in [TESTES.md](TESTES.md) (in Portuguese).

## Limits

- **The skill does not replace a lawyer** in regulated sectors, prize draws, pieces involving children and comparisons with competitors.
- **The truth of a claim is not verified.** The skill identifies which document is missing and who to ask for it.
- **Images that were not sent are left out of the analysis.**
- **The quality of the idea and the creation of the campaign are out of scope.**
- **The review considers only Brazilian rules.**

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/antes-de-publicar), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `antes-de-publicar` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and send the campaign.

Code execution must be enabled in the settings. With web search enabled, the skill checks whether the rule is still in force. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/antes-de-publicar
/plugin install antes-de-publicar@antes-de-publicar
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/antes-de-publicar -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Related skills

| Goal | Resource |
|---|---|
| Check whether a finished campaign can be published | Antes de publicar |
| Consolidate the brand's rules in one file | [Kanon](https://github.com/diegodcisaac/kanon) |
| Check whether a statistic holds up | [Básanos](https://github.com/diegodcisaac/basanos) |
| Decide whether a sponsorship or partnership is consistent with the brand | [Ethos](https://github.com/diegodcisaac/Ethos) |
| Consult the rules while writing the piece | [publicidade-legal-br](https://github.com/robsoncavalcante/publicidade-legal-br), by Robson Cavalcante |

## Credits

Ordering by severity comes from the code review in [gstack](https://github.com/garrytan/gstack), by Garry Tan. The distinction between exaggeration and a measurable claim is established practice and also appears in Anthropic's [marketing-claims-review](https://github.com/anthropics/claude-for-legal). [CREDITOS.md](CREDITOS.md) (in Portuguese) details the contribution of each source.

If a rule has changed or is wrong, [open an issue](https://github.com/diegodcisaac/antes-de-publicar/issues). Changes are in the [version history](CHANGELOG.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
