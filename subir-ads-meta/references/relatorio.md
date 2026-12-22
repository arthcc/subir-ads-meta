# Relatório final e recomendações

Depois de publicar, a pessoa recebe duas coisas: o que subiu e o que fazer a seguir. Faça sem esperar pedido. O anúncio novo ainda não tem resultado, então as recomendações saem do histórico da conta e da campanha, nunca de previsão inventada.

## Parte 1: o que subiu

Do estado relido na Meta, não da memória:

| Campanha | Conjunto | Anúncio | Orçamento e saldo | Termina | Situação |
|---|---|---|---|---|---|

Abaixo da tabela, em linhas curtas: destino, pixel, prévia, o que foi pausado ou reativado no caminho e **o que não para sozinho**. Em seguida, o texto do WhatsApp (`modelos.md`).

## Parte 2: ler os números antes de opinar

Só leitura, das campanhas mexidas e das parecidas na mesma conta:

1. `ads_get_ad_entities` nos últimos 7 e 28 dias, por conjunto e por anúncio: gasto, resultados, custo por resultado, CTR, frequência e, se houver venda, compras e retorno. Se a resposta trouxer `next_actions` obrigatórias de leitura, siga-as.
2. `ads_get_opportunity_score`: a nota é **da conta**, não da campanha, e a lista é só parte das recomendações da Meta.
3. Se precisar de tendência, `ads_insights_performance_trend`.

Use nomes que a pessoa entende: "custo por clique", não a sigla sozinha. Compare só o que é comparável: mesmo objetivo e mesmo período. Tráfego se mede por clique, vendas por compra.

**Pouco dado não sustenta conclusão.** Um conjunto com poucos cliques ou nenhuma compra não é "ruim", é "ainda não dá para saber". Diga isso e quando olhar de novo.

## Parte 3: recomendar

De **duas a quatro** recomendações, a mais importante primeiro. Cada uma com:

- **O que fazer**, específico: qual conjunto, anúncio ou valor.
- **Por quê**, com o número da conta que sustenta.
- **Risco ou custo**, em poucas palavras.

O que costuma valer a pena olhar:

- **Saldo e prazo.** Orçamento total é distribuído até o fim do conjunto. Se a oferta acaba antes, parte sobra; talvez valha antecipar o fim ou concentrar a verba.
- **Tráfego sem conversão.** Muitos cliques e poucas compras pedem conferir página e pixel antes de pôr mais dinheiro.
- **Cansaço.** Frequência subindo com CTR caindo sugere arte nova.
- **Verba espalhada.** Vários conjuntos pequenos e parecidos rendem pouco aprendizado; considere juntar.
- **Remarketing em oferta com prazo.** Quem já visitou ou pôs no carrinho costuma ser o público mais próximo da compra. Confira se há conjunto para ele e se o público tem tamanho.
- **Arte.** Falta formato para algum posicionamento? Todos os anúncios dizem a mesma coisa? Sugira o próximo criativo concreto.
- **Sequência da oferta.** Para virada de lote: "vira amanhã", "último dia", "novo lote". Programe o fim de cada peça para a frase não ficar errada.
- **Medição.** Pixel que não dispara ou é de outro evento vem antes de qualquer otimização.

Recomendações da Meta entram se fizerem sentido para o caso. Não repasse a lista inteira nem trate a nota como meta: parte delas é gastar mais ou ceder controle do público. Se discordar de uma, diga por quê.

Não prometa resultado. Mudar muita coisa de uma vez, ou logo após publicar, atrapalha a leitura; diga quando esperar.

## Parte 4: fechar

Recomendar não é aplicar. Nada de mudar orçamento, público ou status com base nisto sem um sim. Termine com uma pergunta só, sobre a recomendação mais importante, ou sem pergunta se nada precisar de decisão.

Se houver a ferramenta `offer_report`, siga a descrição dela depois da análise. Também pode oferecer uma nova leitura quando houver dado, em geral no dia seguinte para oferta curta.

## Formato

```text
**No ar:** <n> anúncios em <n> campanhas, até <data e hora>.
<tabela>
<destino, pixel, prévia, pendências>

<bloco do WhatsApp>

**O que os números mostram (<período>)**
<duas ou três linhas>

**O que eu faria**
1. <ação>. <motivo com número>. <risco>
2. ...
```
