# Testes

Os testes foram feitos em 29/12/2026, com 17 campanhas fictícias e 53 respostas. Cada resposta veio de uma sessão nova da IA, que recebia a skill e o pedido, ou apenas o pedido. Os problemas esperados foram registrados antes.

## Síntese

A skill não aumenta de forma relevante o número de problemas encontrados e não vence sempre. Nas duas últimas rodadas, com a entrega refeita, empatou com a mesma IA sem skill: foi a preferida em 7 de 14 leituras às cegas.

## As cinco rodadas com juízes

Dois juízes, também IA, leram as respostas sem saber a origem de cada uma. Um assumiu o papel de gerente de marketing com pouco tempo. O outro, o de advogada.

| Rodada | Campanhas | A skill foi a preferida em |
|---|---|---|
| 1 | seis | 4 de 12 leituras (contra duas alternativas) |
| 2 | quatro novas | 5 de 8 |
| 2, repetição da clínica | uma | 0 de 2 |
| 4 | duas novas e quatro repetidas | **1 de 12** |
| 5 | três novas e uma repetida | 4 de 8 |
| 6, a última com juízes | duas novas e uma repetida | 3 de 6 |

A rodada 3 refez duas respostas, sem juízes. Na rodada 1, a terceira resposta vinha de um pedido mais elaborado, sem skill: "ordene por gravidade, cite o artigo, dê a frase corrigida e seja curto".

### A rodada 6, caso a caso

| Campanha | O gerente preferiu | A advogada preferiu |
|---|---|---|
| Chá, quatro peças e um MARCA.md (repetida) | sem a skill, por pouco | com a skill, por pouco |
| Marca de bolsa, com sorteio e "couro vegetal" | com a skill, por pouco | com a skill, por pouco |
| Energia solar, com financiamento | sem a skill, claramente | sem a skill, por pouco |

## Falhas e correções

- **Rodada 1.** Na clínica odontológica, o texto "corrigido" manteve o preço e as parcelas, sem avisar que a lei dos dentistas restringe esse anúncio. Desde então, o texto corrigido passa pela mesma revisão, e o que depende de autorização fica fora dele.
- **Rodada 2.** A clínica perdeu de novo: a skill tratava o preço como dado pendente, quando o anúncio é restrito por lei. A correção introduziu a pergunta "proibido ou sem prova?".
- **Entre a 2 e a 4.** Relemos as regras no texto original e corrigimos as divergências. O que não conseguimos ler foi retirado.
- **Rodada 4.** Foi o pior resultado. As respostas eram curtas e corretas, mas entregavam trechos para a pessoa montar. A IA sem a skill entregava as peças prontas. A skill passou a fazer o mesmo.
- **Rodada 5.** Uma condição para enviar, o link para sair da lista de e-mails, aparecia no fim da resposta. Agora aparece no início.
- **Depois da rodada 6.** As instruções não mudaram. As regras passaram por uma segunda verificação com o original, frase por frase, e várias ficaram mais precisas. Refizemos os dois casos que mais dependem delas, a clínica e a cerveja: as respostas acertaram os pontos graves. **Essas correções não passaram por juízes.** Os dois exemplos do repositório são respostas da rodada 6.

## Desempenho comparado

- **Com a skill:** os dois juízes elogiaram os colchetes nas informações não confirmadas. A advogada elogiou as regras atuais, como a portaria de 2026 sobre publi, que nenhuma resposta sem a skill citou.
- **Sem a skill:** a IA pesquisa o assunto com mais profundidade. Na energia solar, só ela encontrou um encargo que entra em vigor em 2027 e altera o cálculo da economia. Às vezes também entrega a mensagem pronta para o cliente.

## Extensão das respostas

| Rodada | Com a skill | Sem a skill |
|---|---|---|
| 1, média de seis | 373 palavras | 623 |
| 2, média de quatro | 325 | 582 |
| 4, média de seis | 424 | 725 |
| 5, média de quatro | 617 | 784 |
| 6, média de três | 738 | 768 |

A resposta cresceu porque passou a incluir as peças inteiras. A lista de problemas continua curta, mas a economia de leitura das primeiras versões deixou de existir.

## Quando a skill não compensa

- **Em uma dúvida isolada**, como "posso dizer isto?". A IA sem a skill resolve.
- **Quando o assunto pede pesquisa de mercado ou precedente.** Peça essa pesquisa separadamente ou use a IA sem a skill.
- **Quando já há jurídico revisando.**

## Limites destes testes

- São poucas campanhas, escolhidas pelo autor da skill. Uma ou duas leituras já mudariam o resultado.
- Os juízes são IA no papel de gerente e de advogada. Nenhum advogado leu as respostas.
- Usamos um único modelo, dos mais capazes, com busca na web. Em modelos menores ou sem busca, o resultado pode ser diferente.
- A IA sem a skill talvez responda melhor aqui do que em uma conversa comum, porque o ambiente trazia regras de rigor com fontes.
- Na rodada 6, por efeito do sorteio, a resposta da skill foi sempre a segunda a ser lida.
- Uma resposta da rodada 4 foi descartada e refeita, porque a IA tinha lido no exemplo a solução do próprio caso.
- Não testamos imagens nem o acionamento automático da skill no momento certo.
