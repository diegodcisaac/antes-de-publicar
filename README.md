<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Antes de publicar e a frase: A IA lê a campanha inteira, diz o que trava e entrega o texto que entra no lugar. À direita, a ursa Chocolat sentada, em fundo amarelo">
</picture>

# Antes de publicar

**Cole a campanha antes de apertar o botão. Saiba o que não pode sair e o que ainda precisa de prova, e receba as peças prontas para usar no lugar.**

[English version](README.en.md)

Serve para quem aprova peça: gente de marketing, agência, social media, dono de negócio, influenciador. A IA lê o post, o e-mail, a página e o briefing juntos, ordena os problemas por gravidade e cita a regra brasileira ao lado, do CONAR ou do Código de Defesa do Consumidor (CDC).

Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho.

> **É alerta, não parecer jurídico.** Ela nunca diz que a campanha está aprovada. O máximo é "não achei nada que trave", com a lista do que não viu.

## Experimente

Copie um destes e cole as suas peças:

- "Posso publicar? [peças]"
- "Revisa esta campanha antes de sair: [post, e-mail, página]"
- "Este briefing para influenciador tem algo errado? [briefing]"
- "Essa promoção está certa? [texto, preço normal e regras]"

Conte o contexto: preço normal, até quando vale, quem recebe para falar, que prova existe. Antes de enviar, tire nomes de clientes e o que for confidencial.

## Os quatro graus

| Grau | O que quer dizer | O que acontece |
|---|---|---|
| **Trava** | O problema está à vista, e nenhum documento salva a frase | Não sai assim |
| **Falta prova** | Pode ser verdade, e ninguém mostrou o papel | Só sai com o documento, ou sem a frase |
| **Corrige** | Está errado ou confuso, e o conserto é rápido | Sai depois do ajuste |
| **Comentário** | Funciona, e ficaria melhor | Você decide |

A pergunta que separa os graves dos outros: **o que apagar o post não desfaz?** Compra feita, oferta prometida, e-mail disparado, criança exposta.

## Veja funcionando

> **Post:** "O chá mais gostoso do Brasil agora com 30% OFF no site. Só até domingo, 11/01!"
>
> **E-mail:** "Frete grátis para todo o Brasil. 25% de desconto em todo o site até sábado, 10/01." No rodapé: "para compras acima de R$ 149 nas regiões Sul e Sudeste."
>
> **Trava · frete.** O rodapé desmente a promessa.
> **Trava · oferta.** São dois descontos e dois prazos, e o cliente pode exigir o que leu. Em 2027, 10/01 cai num domingo.
> **"O chá mais gostoso do Brasil" pode ficar:** é exagero evidente.

Leia as revisões inteiras:

- [Uma campanha com quatro peças](skills/antes-de-publicar/exemplos/campanha-inteira.md), com influenciadora, promoção e apelo ambiental
- [Um anúncio sem problema](skills/antes-de-publicar/exemplos/peca-limpa.md), porque ela também sabe dizer "pode seguir"

## O que ela olha

1. **Promessa:** o que dá para medir e ninguém provou.
2. **Oferta:** preço, "de/por", grátis, parcela, prazo, sorteio.
3. **Aviso de publi:** se dá para perceber de cara que é publicidade.
4. **Pessoas:** criança, saúde, medo, discriminação, imagem de alguém.
5. **Os outros:** comparação com concorrente e uso do que é alheio.
6. **Setor:** álcool, saúde, comida, crédito, curso, imóvel e outros.
7. **Marca e conjunto:** se uma peça contradiz a outra, ou a marca.

As regras foram lidas no texto original em 29/12/2026 e incluem mudanças recentes: a portaria de setembro de 2026 sobre publi, a medida provisória que proibiu a publicidade de bets e a reforma das regras de sustentabilidade do CONAR. O que não conseguimos ler assim, como as normas da Anvisa, do Banco Central e da CVM, não entrou como regra: a skill avisa e manda consultar. A lista está em [regras.md](skills/antes-de-publicar/references/regras.md).

## Com a sua marca

Se houver um arquivo `MARCA.md`, com as regras de voz, mensagens, provas e proibições da marca, ela usa e cita o código da regra. Quem monta esse arquivo é a [Kanon](https://github.com/diegodcisaac/kanon). Sem ele, funciona do mesmo jeito e confere só o que você contou.

## O que os testes mostraram

Uma IA boa já acha a maior parte dos problemas sem a skill. Em leituras às cegas, as duas empataram: a skill foi a preferida em 7 de 14, nas duas últimas rodadas. Em uma rodada anterior, perdeu em 11 de 12, e a entrega foi refeita.

O que ela traz é um jeito constante de responder: os graves no alto, a regra brasileira ao lado e colchetes no que ninguém confirmou. A IA sozinha às vezes pesquisa mais fundo no assunto da campanha. É pouca amostra, e os juízes também eram IA. Tudo está em [TESTES.md](TESTES.md).

## O que ela não faz

- **Não dá parecer jurídico** nem substitui o advogado em setor regulado, sorteio, criança ou comparação com concorrente.
- **Não confere se a promessa é verdade.** Diz que documento falta e a quem pedir.
- **Não vê a imagem que você não enviou.**
- **Não julga se a ideia é boa** nem cria a campanha.
- **Não cobre leis de outros países.**

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `antes-de-publicar` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e cole a sua campanha.

A execução de código precisa estar ligada nas configurações. Com a busca na web ligada, ela confere se a regra continua valendo. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/antes-de-publicar
/plugin install antes-de-publicar@antes-de-publicar
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/antes-de-publicar -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Quando usar outra

| Você quer | Use |
|---|---|
| Saber se a campanha pronta pode sair | Esta |
| Juntar as regras da marca em um arquivo | [Kanon](https://github.com/diegodcisaac/kanon) |
| Saber se uma estatística se sustenta | [Básanos](https://github.com/diegodcisaac/basanos) |
| Decidir se um patrocínio ou parceria cabe na marca | [Ethos](https://github.com/diegodcisaac/Ethos) |
| Uma lista de regras para escrever a peça | [publicidade-legal-br](https://github.com/robsoncavalcante/publicidade-legal-br), de Robson Cavalcante |

## Créditos

A ordem por gravidade vem da revisão de código do [gstack](https://github.com/garrytan/gstack), de Garry Tan. A separação entre exagero e promessa que se mede é prática conhecida, e está também na [marketing-claims-review](https://github.com/anthropics/claude-for-legal), da Anthropic. O que veio de cada um está em [CREDITOS.md](CREDITOS.md).

Regra mudou ou está errada? [Abra uma issue](https://github.com/diegodcisaac/antes-de-publicar/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
