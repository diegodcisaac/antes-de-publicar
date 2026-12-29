# Créditos

Esta página reúne as fontes do projeto. Recomendamos a leitura dos originais.

## Origem do método

| Ideia | De quem é |
|---|---|
| Separar bloqueio de observação, exigir evidência de cada bloqueio e excluir da lista o que é irrelevante | Revisão de código do [gstack](https://github.com/garrytan/gstack/blob/main/review/SKILL.md), de Garry Tan (MIT) |
| Perguntar o que é irreversível | A mesma revisão pergunta o que desfazer o código não desfaz. Aqui a pergunta é "o que apagar o post não desfaz?" |
| Separar o exagero da promessa mensurável e listar quem deve enviar cada comprovação | Prática conhecida em revisão de anúncio, organizada também na [marketing-claims-review](https://github.com/anthropics/claude-for-legal/blob/main/product-legal/skills/marketing-claims-review/SKILL.md), da Anthropic (Apache 2.0) |
| Citar só a regra que explica o achado | A mesma skill da Anthropic |

O texto desta skill é original. Nenhum trecho das outras foi copiado.

**O que é formulação deste projeto:** os quatro graus com os testes que os separam, as sete leituras, a comparação entre as peças da campanha, a revisão do próprio texto corrigido, a ligação com o `MARCA.md` e os exemplos.

## Origem das regras

As regras vêm dos textos oficiais, com link em [regras.md](skills/antes-de-publicar/references/regras.md) e [setores.md](skills/antes-de-publicar/references/setores.md): Planalto, Câmara dos Deputados, Diário Oficial da União, CONAR, Ministério da Justiça, STJ, Conanda e conselhos federais de medicina e de odontologia. A leitura foi feita no texto original em 29/12/2026. O que não conseguimos ler dessa forma não foi incluído como regra.

A lista [publicidade-setores-regulados](https://github.com/LucasFerrazSEO/publicidade-setores-regulados), de Lucas Ferraz (CC BY 4.0), nos levou à medida provisória das bets e é um bom ponto de partida para os setores que não cobrimos.

## Skills semelhantes

Já existiam skills brasileiras sobre o assunto. Consultamos estas em 29/12/2026, e uma delas pode atender melhor ao seu caso:

- [publicidade-legal-br](https://github.com/robsoncavalcante/publicidade-legal-br), de Robson Cavalcante (MIT): 130 regras com a fonte, para escrever e revisar. Cobre mais assuntos do que esta, como proteção de dados e direitos autorais
- [claude-legal-br](https://github.com/Bossmann007/claude-legal-br), de Bossmann007 (Apache 2.0): adaptação brasileira das skills jurídicas da Anthropic, pensada para bancas pequenas e jurídicos internos
- [marketing-claims-review](https://github.com/anthropics/claude-for-legal), da Anthropic: revisão frase a frase, com as regras dos Estados Unidos como exemplo

Esta skill se diferencia por ler a campanha inteira, ordenar os problemas por gravidade e entregar o texto pronto.

## Formato

A skill segue a especificação [Agent Skills](https://agentskills.io).

## Correções

Se você é autor de uma ideia citada ou se uma regra mudou, [abra uma issue](https://github.com/diegodcisaac/antes-de-publicar/issues).
