<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Antes de publicar e a frase: A IA revisa a campanha, aponta o que impede a publicação e entrega o texto corrigido. À direita, a ursa Chocolat sentada, em fundo amarelo">
</picture>

# Antes de publicar

**Submeta a campanha a uma revisão antes de publicar. A IA aponta o que impede a publicação, indica o que depende de comprovação e entrega o texto corrigido.**

[English version](README.en.md)

A revisão atende quem aprova peças: equipes de marketing, agências, profissionais de social media, donos de negócio e influenciadores. A IA analisa em conjunto o post, o e-mail, a página e o briefing, ordena os problemas por gravidade e cita a regra brasileira aplicável, do CONAR ou do Código de Defesa do Consumidor (CDC).

O formato é o de uma skill, um pacote de instruções que orienta um agente de IA na execução de um método.

> **O resultado é um alerta e não substitui parecer jurídico.** A skill nunca declara a campanha aprovada. A conclusão mais favorável é "não achei nada que trave", com a lista do que não foi analisado.

## Os quatro graus

| Grau | Significado | Consequência |
|---|---|---|
| **Trava** | O problema está evidente, e nenhum documento sustenta a frase | A peça não pode ser publicada como está |
| **Falta prova** | A afirmação pode ser verdadeira, mas não foi comprovada | A peça depende do documento ou da retirada da frase |
| **Corrige** | Há erro ou ambiguidade de solução rápida | A peça é publicada depois do ajuste |
| **Comentário** | A peça funciona e pode melhorar | A decisão é sua |

O critério de gravidade é uma pergunta: **o que a exclusão do post não desfaz?** São exemplos a compra concluída, a oferta prometida, o e-mail enviado e a criança exposta.

## O que a revisão examina

1. **Promessa:** afirmações mensuráveis sem comprovação.
2. **Oferta:** preço, "de/por", gratuidade, parcelamento, prazo e sorteio.
3. **Identificação publicitária:** se o público reconhece de imediato que se trata de publicidade.
4. **Pessoas:** crianças, saúde, medo, discriminação e uso de imagem.
5. **Terceiros:** comparação com concorrentes e uso de conteúdo alheio.
6. **Setor:** álcool, saúde, alimentos, crédito, cursos, imóveis e outros.
7. **Marca e conjunto:** contradições entre as peças ou com as regras da marca.

As regras foram lidas no texto original em 29/12/2026 e incluem mudanças recentes: a portaria de setembro de 2026 sobre a identificação de conteúdo patrocinado, a medida provisória que proibiu a publicidade de bets e a reforma das regras de sustentabilidade do CONAR. As normas que não conseguimos ler dessa forma, como as da Anvisa, do Banco Central e da CVM, não foram incluídas. Nesses casos, a skill avisa e recomenda a consulta. A lista está em [regras.md](skills/antes-de-publicar/references/regras.md).

## Exemplo

> **Post:** "O chá mais gostoso do Brasil agora com 30% OFF no site. Só até domingo, 11/01!"
>
> **E-mail:** "Frete grátis para todo o Brasil. 25% de desconto em todo o site até sábado, 10/01." No rodapé: "para compras acima de R$ 149 nas regiões Sul e Sudeste."
>
> **Trava · frete.** O rodapé desmente a promessa.
> **Trava · oferta.** São dois descontos e dois prazos, e o cliente pode exigir o que leu. Em 2027, 10/01 cai num domingo.
> **"O chá mais gostoso do Brasil" pode ficar:** é exagero evidente.

As revisões completas:

- [Uma campanha com quatro peças](skills/antes-de-publicar/exemplos/campanha-inteira.md), com influenciadora, promoção e apelo ambiental
- [Um anúncio sem problema](skills/antes-de-publicar/exemplos/peca-limpa.md), em que a conclusão é "pode seguir"

## Como usar

Envie as peças e adapte um destes pedidos:

- "Posso publicar? [peças]"
- "Revisa esta campanha antes de sair: [post, e-mail, página]"
- "Este briefing para influenciador tem algo errado? [briefing]"
- "Essa promoção está certa? [texto, preço normal e regras]"

Informe o contexto: o preço normal, a validade da oferta, quem é pago para falar e quais provas existem. Antes de enviar o material, remova nomes de clientes e informações confidenciais.

Se houver um arquivo `MARCA.md`, com as regras de voz, mensagens, provas e proibições da marca, a revisão o utiliza e cita o código de cada regra. A skill que cria esse arquivo é a [Kanon](https://github.com/diegodcisaac/kanon). Sem ele, a revisão considera apenas o que você informou.

## Resultados dos testes

Um bom modelo de IA encontra a maior parte dos problemas sem a skill. Em leituras às cegas, os dois empataram: a skill foi a preferida em 7 de 14, nas duas últimas rodadas. Em uma rodada anterior, perdeu em 11 de 12, e a entrega foi refeita.

A skill acrescenta um padrão constante de resposta: problemas graves no início, regra brasileira ao lado e colchetes no que ninguém confirmou. A IA sem a skill às vezes pesquisa com mais profundidade o assunto da campanha. A amostra é pequena, e os juízes também eram IA. O registro completo está em [TESTES.md](TESTES.md).

## Limites

- **A skill não substitui o advogado** em setores regulados, sorteios, peças com crianças e comparações com concorrentes.
- **A veracidade da promessa não é verificada.** A skill indica qual documento falta e a quem pedir.
- **Imagens não enviadas ficam fora da análise.**
- **A qualidade da ideia e a criação da campanha estão fora do escopo.**
- **A revisão considera apenas regras brasileiras.**

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `antes-de-publicar`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e envie a campanha.

A execução de código precisa estar ativada nas configurações. Com a busca na web ativada, a skill verifica se a regra continua em vigor. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/antes-de-publicar
/plugin install antes-de-publicar@antes-de-publicar
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/antes-de-publicar -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Skills relacionadas

| Objetivo | Recurso |
|---|---|
| Verificar se a campanha pronta pode ser publicada | Antes de publicar |
| Consolidar as regras da marca em um arquivo | [Kanon](https://github.com/diegodcisaac/kanon) |
| Verificar se uma estatística se sustenta | [Básanos](https://github.com/diegodcisaac/basanos) |
| Decidir se um patrocínio ou uma parceria é coerente com a marca | [Ethos](https://github.com/diegodcisaac/Ethos) |
| Consultar regras durante a redação da peça | [publicidade-legal-br](https://github.com/robsoncavalcante/publicidade-legal-br), de Robson Cavalcante |

## Créditos

A ordem por gravidade vem da revisão de código do [gstack](https://github.com/garrytan/gstack), de Garry Tan. A distinção entre exagero e promessa mensurável é prática conhecida e também está na [marketing-claims-review](https://github.com/anthropics/claude-for-legal), da Anthropic. O arquivo [CREDITOS.md](CREDITOS.md) detalha a contribuição de cada fonte.

Se uma regra mudou ou está errada, [abra uma issue](https://github.com/diegodcisaac/antes-de-publicar/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
