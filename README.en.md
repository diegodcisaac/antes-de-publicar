<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Antes de publicar and the line: The AI reads the whole campaign, says what must stop and gives you the text to use instead. On the right, Chocolat the bear, sitting on a yellow background">
</picture>

# Antes de publicar: before you publish

**Paste the campaign before you press the button. Learn what can't go out and what still needs proof, and get finished pieces to use instead.**

[Versão em português](README.md)

It is for people who approve ads in Brazil: marketing teams, agencies, social media managers, business owners, influencers. The AI reads the post, the email, the page and the brief together, orders the problems by severity and names the Brazilian rule next to each one, from CONAR (the advertising self-regulation council) or the Consumer Defense Code (CDC).

The skill is written in Portuguese and answers in the language you write in. We tested it only in Portuguese, and it covers only Brazilian rules.

> **It raises alerts. It is not legal advice.** It never says that a campaign is approved. The most it says is "I found nothing that must stop", followed by what it did not see.

## Try it

- "Can I publish this? [pieces]"
- "Review this campaign before it goes out: [post, email, page]"
- "Is anything wrong with this influencer brief? [brief]"
- "Is this promotion right? [text, normal price and rules]"

Give the context: the normal price, the end date, who is paid to speak, what proof exists. Remove client names and anything confidential first.

## The four levels

| Level | What it means | What happens |
|---|---|---|
| **Trava** (stop) | The problem is in plain sight, and no document can save the sentence | It doesn't go out like this |
| **Falta prova** (proof missing) | It may be true, and nobody has shown the document | It goes out with the document, or without the sentence |
| **Corrige** (fix) | It is wrong or confusing, and quick to repair | It goes out after the fix |
| **Comentário** (comment) | It works, and could be better | You decide |

The question behind the levels: **what does deleting the post not undo?** A purchase made, an offer promised, an email sent, a child exposed.

## See it work

> **Post:** "The tastiest tea in Brazil, now 30% OFF. Only until Sunday, 11 January!"
>
> **Email:** "Free shipping to all of Brazil. 25% off until Saturday, 10 January." In the footer: "for orders above R$ 149 in the South and Southeast."
>
> **Stop · shipping.** The footer contradicts the promise.
> **Stop · offer.** Two discounts and two end dates, and the customer can demand what they read. In 2027, 10 January is a Sunday.
> **"The tastiest tea in Brazil" can stay:** it is an obvious exaggeration.

Full reviews, in Portuguese: [a campaign with four pieces](skills/antes-de-publicar/exemplos/campanha-inteira.md) and [an ad with nothing wrong](skills/antes-de-publicar/exemplos/peca-limpa.md).

## What it looks at

Promises, offers, disclosure of paid content, people (children, health, fear, discrimination), competitors, regulated sectors, and whether the pieces contradict one another or the brand. If the brand has a `MARCA.md` file, the skill uses it. [Kanon](https://github.com/diegodcisaac/kanon) builds that file.

The rules were read in their original text on 29 December 2026. They include recent changes: the September 2026 ordinance on paid content, the provisional measure that banned betting ads and CONAR's new sustainability rules. What we could not read that way, such as the rules from Anvisa (health), the Central Bank and CVM (securities), is not in the skill as a rule: it says so and sends you to the source. The list is in [regras.md](skills/antes-de-publicar/references/regras.md) (Portuguese).

## What the tests showed

A good AI already finds most problems without the skill. In blind readings the two tied: the skill was preferred in 7 of 14, over the last two rounds. In an earlier round it lost 11 of 12, and we rebuilt what it delivers.

What it brings is a steady way of answering: the serious problems on top, the Brazilian rule next to each one, and brackets around whatever nobody confirmed. The AI alone sometimes digs deeper into the subject of the campaign. The sample is small, and the judges were also AI. Details in [TESTES.md](TESTES.md) (Portuguese).

## What it doesn't do

- It gives no legal advice and doesn't replace a lawyer.
- It doesn't check whether a claim is true. It says which document is missing and who to ask.
- It doesn't see an image that you didn't send.
- It doesn't judge the idea or create the campaign.

## Install

**Claude app:** click **Code**, then **Download ZIP**. Unzip it, open the `skills` folder and zip the `antes-de-publicar` folder inside it. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the file. If your menu shows **Customize**, go to Skills, click **+**, **Create skill** and **Upload a skill**. [Official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code:**

```
/plugin marketplace add diegodcisaac/antes-de-publicar
/plugin install antes-de-publicar@antes-de-publicar
```

**Other agents** (needs [Node.js](https://nodejs.org) 22.20 or newer):

```bash
npx skills add diegodcisaac/antes-de-publicar -g
```

## Credits

Ordering by severity comes from the code review in [gstack](https://github.com/garrytan/gstack), by Garry Tan. Telling exaggeration from a measurable promise is common practice, also found in Anthropic's [marketing-claims-review](https://github.com/anthropics/claude-for-legal). The rest is in [CREDITOS.md](CREDITOS.md) (Portuguese).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by its ear">

Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with help from Chocolat, the personal AI assistant who appears in the images on this page.

## License

[MIT](LICENSE).
