# Testes

Feitos em 29/12/2026, com 17 campanhas inventadas e 53 respostas. Cada resposta veio de uma IA nova, que recebia só a skill e o pedido, ou só o pedido. O que esperávamos encontrar foi escrito antes.

## O resultado, em uma linha

A skill não faz a IA achar muito mais problemas nem ganha sempre. Nas duas últimas rodadas, com a entrega refeita, ela empatou com a mesma IA sem skill: foi a preferida em 7 de 14 leituras às cegas.

## As cinco rodadas com juízes

Dois juízes, também IA, leram as respostas sem saber de onde vinham. Um lia como gerente de marketing com pressa. A outra, como advogada.

| Rodada | Campanhas | A skill foi a preferida em |
|---|---|---|
| 1 | seis | 4 de 12 leituras (contra duas alternativas) |
| 2 | quatro novas | 5 de 8 |
| 2, repetição da clínica | uma | 0 de 2 |
| 4 | duas novas e quatro repetidas | **1 de 12** |
| 5 | três novas e uma repetida | 4 de 8 |
| 6, a última com juízes | duas novas e uma repetida | 3 de 6 |

A rodada 3 refez duas respostas, sem juízes. Na rodada 1, a terceira resposta vinha de um pedido caprichado, sem skill: "ordene por gravidade, cite o artigo, dê a frase corrigida e seja curto".

### A rodada 6, caso a caso

| Campanha | O gerente preferiu | A advogada preferiu |
|---|---|---|
| Chá, quatro peças e um MARCA.md (repetida) | sem a skill, por pouco | com a skill, por pouco |
| Marca de bolsa, com sorteio e "couro vegetal" | com a skill, por pouco | com a skill, por pouco |
| Energia solar, com financiamento | sem a skill, claramente | sem a skill, por pouco |

## O que deu errado, e o que mudou

- **Rodada 1.** Na clínica odontológica, o texto "corrigido" manteve o preço e as parcelas, sem avisar que a lei dos dentistas restringe esse anúncio. Desde então, o texto corrigido passa pela mesma revisão, e o que espera autorização fica fora dele.
- **Rodada 2.** A clínica perdeu de novo: a skill tratava o preço como dado que falta, e não como anúncio restrito. Daí veio a pergunta "proibido ou sem prova?".
- **Entre a 2 e a 4.** Relemos as regras no texto original e corrigimos o que não batia. O que não conseguimos ler saiu.
- **Rodada 4.** A pior. As respostas eram curtas e certas, mas devolviam trechos para a pessoa montar. A IA sozinha devolvia as peças prontas. A skill passou a fazer o mesmo.
- **Rodada 5.** Uma condição para enviar, o link para sair da lista de e-mails, tinha ficado no fim da resposta. Agora fica no alto.
- **Depois da rodada 6.** As instruções não mudaram. As regras passaram por uma segunda conferência com o original, frase por frase, e várias ficaram mais precisas. Refizemos os dois casos que mais dependem delas, a clínica e a cerveja: as respostas acertaram os pontos graves. **Essas correções não passaram por juízes.** Os dois exemplos do repositório são respostas da rodada 6.

## Onde cada uma vai melhor

- **Com a skill:** as duas leituras elogiaram os colchetes no que ninguém confirmou. A advogada elogiou as regras atuais, como a portaria de 2026 sobre publi, que nenhuma resposta sem a skill citou.
- **Sem a skill:** a IA pesquisa mais fundo no assunto. Na energia solar, só ela achou um encargo que entra em vigor em 2027 e muda a conta da economia. Às vezes também traz a mensagem pronta para mandar ao cliente.

## Tamanho

| Rodada | Com a skill | Sem a skill |
|---|---|---|
| 1, média de seis | 373 palavras | 623 |
| 2, média de quatro | 325 | 582 |
| 4, média de seis | 424 | 725 |
| 5, média de quatro | 617 | 784 |
| 6, média de três | 738 | 768 |

A resposta cresceu porque passou a trazer as peças inteiras. A lista de problemas continua curta, mas a economia de leitura das primeiras versões acabou.

## Quando não vale a pena

- **Uma dúvida só**, como "posso dizer isto?". A IA sozinha resolve.
- **Quando o assunto pede pesquisa de mercado ou precedente.** Peça isso à parte, ou use a IA sem a skill.
- **Quando já há jurídico revisando.**

## Limites destes testes

- São poucas campanhas, escolhidas por quem fez a skill. Uma ou duas leituras já mudariam o placar.
- Os juízes são IA fazendo papel de gerente e de advogada. Nenhum advogado leu.
- Usamos um só modelo, dos mais capazes, com busca na web. Em modelos menores, ou sem busca, pode ser diferente.
- A IA sem a skill talvez responda melhor aqui do que em uma conversa comum, porque o ambiente trazia regras de rigor com fontes.
- Na rodada 6, por acaso do sorteio, a resposta da skill foi sempre a segunda a ser lida.
- Uma resposta da rodada 4 foi descartada e refeita, porque a IA tinha lido no exemplo a solução do próprio caso.
- Não testamos imagem nem se a skill é acionada sozinha na hora certa.
