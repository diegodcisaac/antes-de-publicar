# Créditos

Esta página reúne as fontes. A recomendação é sempre ler o original.

## De onde vem o método

| Ideia | De quem é |
|---|---|
| Separar o que bloqueia do que é só observação, exigir prova de cada bloqueio e deixar o ruído fora da lista | Revisão de código do [gstack](https://github.com/garrytan/gstack/blob/main/review/SKILL.md), de Garry Tan (MIT) |
| Perguntar o que não se desfaz depois | A mesma revisão pergunta o que desfazer o código não desfaz. Aqui virou "o que apagar o post não desfaz?" |
| Separar o exagero do que se mede, e listar quem precisa mandar cada prova | Prática conhecida em revisão de anúncio, organizada também na [marketing-claims-review](https://github.com/anthropics/claude-for-legal/blob/main/product-legal/skills/marketing-claims-review/SKILL.md), da Anthropic (Apache 2.0) |
| Citar só a regra que explica o achado | A mesma skill da Anthropic |

O texto desta skill foi escrito do zero. Nenhum trecho das outras foi copiado.

**O que é formulação daqui:** os quatro graus com os testes que os separam, as sete leituras, a comparação entre as peças da campanha, a revisão do próprio texto corrigido, a ligação com o `MARCA.md` e os exemplos.

## De onde vêm as regras

Dos textos oficiais, com link em [regras.md](skills/antes-de-publicar/references/regras.md) e [setores.md](skills/antes-de-publicar/references/setores.md): Planalto, Câmara dos Deputados, Diário Oficial da União, CONAR, Ministério da Justiça, STJ, Conanda e conselhos federais de medicina e de odontologia. Leitura no texto original em 29/12/2026. O que não conseguimos ler assim não entrou como regra.

A lista [publicidade-setores-regulados](https://github.com/LucasFerrazSEO/publicidade-setores-regulados), de Lucas Ferraz (CC BY 4.0), nos levou à medida provisória das bets e serve de porta de entrada para os setores que não cobrimos.

## Skills parecidas

Já existiam skills brasileiras sobre o assunto. Vimos estas em 29/12/2026, e uma delas pode servir melhor ao seu caso:

- [publicidade-legal-br](https://github.com/robsoncavalcante/publicidade-legal-br), de Robson Cavalcante (MIT): 130 regras com a fonte, para escrever e revisar. Cobre mais assuntos do que esta, como proteção de dados e direitos autorais
- [claude-legal-br](https://github.com/Bossmann007/claude-legal-br), de Bossmann007 (Apache 2.0): adaptação brasileira das skills jurídicas da Anthropic, pensada para bancas pequenas e jurídicos internos
- [marketing-claims-review](https://github.com/anthropics/claude-for-legal), da Anthropic: revisão frase a frase, com as regras dos Estados Unidos como exemplo

A diferença desta: ela lê a campanha inteira, põe os problemas em ordem de gravidade e devolve o texto pronto.

## Formato

A skill segue a especificação [Agent Skills](https://agentskills.io).

## Viu algo errado?

Se você é autor de uma ideia citada, ou se uma regra mudou, [abra uma issue](https://github.com/diegodcisaac/antes-de-publicar/issues). Crédito errado é erro, e será corrigido.
