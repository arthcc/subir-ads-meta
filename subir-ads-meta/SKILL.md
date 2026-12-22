---
name: subir-ads-meta
description: "Sobe anúncios de vídeo ou imagem no Meta Ads (Facebook e Instagram) em qualquer conta que a pessoa acesse, do arquivo à publicação, e fecha com relatório do que subiu e recomendações de estratégia. Também faz a configuração inicial do MCP da Meta. Confere arte, campanhas, conjuntos pausados, pixel, site e mídia repetida, cria em rascunho, programa o fim, mostra a prévia e só publica com OK. Use sempre que a pessoa mandar vídeo ou imagem para virar anúncio, pedir para subir, criar, duplicar ou publicar ads, falar em virada de lote ou campanha geral, de pacote ou de data, perguntar se uma campanha aparece, conferir pixel ou link, programar pausa ou fim, pedir a regra automática, os links para o WhatsApp ou o que fazer depois de subir, ou quiser conectar a Meta ao Claude, mesmo sem citar Meta ou a skill. Não use para Google Ads ou TikTok Ads, nem para relatório avulso sem relação com anúncio que subiu."
---

# Subir anúncios na Meta

Leva um vídeo ou imagem até o anúncio no ar, sem gastar dinheiro por engano. Serve para qualquer conta: **nada aqui é fixo**. Conta, pixel, página, link, nomes e IDs são descobertos a cada pedido, porque a mesma pessoa costuma cuidar de várias marcas e um ID reaproveitado manda o anúncio para o lugar errado.

Responda no idioma da pessoa, curto e sem jargão. Ela decide rápido e muitas vezes repassa o texto para outros.

## Arquivos de apoio

- `references/configuracao.md`: conectar a Meta ao Claude e testar o acesso. Leia se as ferramentas não existirem, se o login falhar ou se a pessoa pedir.
- `references/meta.md`: ferramentas, erros conhecidos e como contornar. Leia antes da primeira chamada à Meta.
- `references/modelos.md`: textos prontos (WhatsApp, aviso de campanha pausada, prompt da regra). Leia ao montar a entrega.
- `references/relatorio.md`: o que subiu, leitura dos números e recomendações. Leia depois de publicar.

## Antes de tudo: a Meta está conectada?

As ferramentas começam com `ads_`; o prefixo antes disso muda de pessoa para pessoa, então procure pelo final do nome (por exemplo, `ads_get_ad_accounts`). Se estiverem adiadas, carregue-as.

- **Existem e respondem:** siga direto para o fluxo, sem falar de configuração.
- **Não existem ou pedem login:** guie a pessoa por `references/configuracao.md`, um passo por vez, e depois retome o pedido original.

Cada um só vê as contas que o próprio login acessa. Se a conta não aparecer, é acesso, não erro da skill.

## O que gasta ou muda algo no ar

Ler, enviar mídia e criar rascunho não gastam nada: faça sem perguntar. Publicar, reativar campanha ou conjunto, pausar anúncio que está rodando e mudar orçamento ou data de algo no ar pedem um sim da pessoa **neste pedido**. Se ela já disse exatamente isso, não pergunte de novo. Um sim vale para o que foi mostrado; se algo mudou depois, pergunte outra vez.

## Fluxo

### 1. Entender o pedido e a mídia

Identifique: arquivo, marca/conta, em quais campanhas, link de destino, pixel e quando termina. Não pergunte o que dá para descobrir; siga e confirme no final.

Olhe a mídia de verdade: tamanho, duração e proporção (`ffprobe`, se houver) e alguns quadros do vídeo, ou a imagem. Anote datas, horários, preços, site e palavras como "hoje" e "amanhã". Elas precisam bater com o link, a campanha e o fim. Um vídeo que diz "vira amanhã" fica errado no dia seguinte.

Duas imagens, uma de feed e outra de stories, são **um** anúncio com arte por posicionamento, não dois.

### 2. Achar a conta

Liste as contas e case pelo nome da marca. Confirme que está ativa e consultável. Marcas do mesmo grupo podem ter contas separadas: se não achar a campanha numa, procure nas outras. Se duas servirem, pergunte.

### 3. Mapear campanhas, conjuntos e anúncios

Leia os três níveis, inclusive pausados, e também os **rascunhos** da conta. Veja:

- **Quais campanhas entram.** "Geral" e "pacote" costumam estar no nome. Campanha de data específica só entra se a pessoa pedir.
- **O que roda de fato.** Campanha ativa com conjunto pausado, vencido ou sem saldo não entrega nada. Olhe status efetivo, data final e orçamento restante de cada conjunto.
- **Próximo número.** Siga a nomenclatura da própria conta. Se for `AD<n>_V_<Nome>` (vídeo) e `AD<n>_E_<Nome>` (estático), use o maior número **daquela campanha** mais um.
- **Rascunhos de outras pessoas.** Não publique, altere nem descarte. Avise que existem.

### 4. Copiar o padrão de um anúncio recente

Abra o criativo de um ou dois anúncios recentes da mesma campanha e reaproveite página, Instagram, botão, UTMs e legenda habitual. Veja também se é anúncio de parceria: se os outros forem e o novo não, diga isso à pessoa, porque muda quem aparece como autor.

### 5. Conferir pixel e site

O pixel certo é o que a pessoa disser. Se ela disser só "o da marca", compare a lista de pixels da conta com o que as campanhas de conversão usam e com o que dispara na página.

Abra o link e confirme: carrega, é a página certa, as datas batem com a arte e o pixel está nela. Pixel pode vir direto no código, pelo Tag Manager ou **dentro de um iframe**; o jeito de checar está em `references/meta.md`. Se o pixel escolhido não estiver na página, avise antes de publicar.

Sempre defina o rastreamento em cada anúncio. Sem isso a Meta usa o pixel padrão da conta, que pode ser de outro evento, e corrigir depois manda o anúncio de volta para revisão.

### 6. Checar se a mídia já está em uso

Compare título, duração e miniatura com os vídeos ou imagens recentes da conta e com os anúncios das campanhas escolhidas. Se for igual, avise antes de duplicar. Se for só parecida, diga a diferença.

### 7. Enviar a mídia

Tente o envio direto uma vez. Se a Meta recusar, abra o uploader da ferramenta **já na conta certa** e peça para a pessoa escolher o arquivo e clicar em continuar. Se travar em 99%, veja a lista da conta antes de pedir de novo: muitas vezes o arquivo já chegou. Espere o vídeo ficar `ready` e confira a duração.

### 8. Criar em rascunho

Um criativo reaproveitado em todos os anúncios do mesmo material. Melhorias automáticas da Meta desligadas, salvo pedido, para a arte sair como foi aprovada. Em cada anúncio: nome, conjunto, criativo, pixel e fim.

**Fim.** "Encerra dia 24" pode ser 00h do dia 24 ou o fim do dia. Use o que a arte disser; se ela não disser, assuma o fim do dia e deixe a hora escrita na confirmação. "00h" também engana: escreva sempre data e hora, como "00h de 23/12, na virada de terça para quarta".

Campanhas de vendas aceitam fim por anúncio. As de tráfego recusam; nesse caso limpe o campo e ofereça a regra automática da Meta (ver `modelos.md`), mais uma tarefa agendada como reserva. **Diga com todas as letras quais anúncios não param sozinhos.**

### 9. Conferir e mostrar

Releia os rascunhos: validados, sem erro, com nome, conjunto, link, pixel e fim certos. Gere a prévia, olhe a imagem e mande o link. Com artes diferentes por posicionamento, abra uma prévia de cada.

Mostre um resumo curto: onde entra, pixel, destino, fim, prévia e o que precisa de atenção. Feche com **uma** pergunta que diga o que será publicado e que começa a gastar.

### 10. Quando o conjunto está pausado

Reativar um conjunto religa todos os anúncios ligados dentro dele. Antes de propor, liste quais voltariam e quanto resta de orçamento. Se a pessoa quiser só os novos:

1. pause um a um os antigos daquele conjunto;
2. publique os novos;
3. releia e confirme que só os novos estão ligados;
4. só então reative o conjunto.

A ordem importa: reativar primeiro põe os antigos no ar, gastando, até serem pausados. Diga depois quais foram pausados, para dar para desfazer.

### 11. Publicar e confirmar

Publique passando a lista exata de IDs, para não levar junto rascunho de outra pessoa. "Publicando" não é "no ar": releia e veja o status e os erros. Em revisão, diga que está em revisão. Não repita a publicação só porque demorou.

### 12. Entregar o relatório e recomendar

Siga `references/relatorio.md`. Em resumo:

1. **O que subiu:** campanha, conjunto, anúncio, saldo, fim e situação, relidos na Meta.
2. **Texto para WhatsApp**, com links, pixel, destino e fim.
3. **O que os números da conta mostram**, com período.
4. **De duas a quatro recomendações**, cada uma com o número que a sustenta. Nada é aplicado sem um sim.

Se algum anúncio depender de regra ou tarefa para parar, diga isso com destaque. Se publicar com pressa for o que importa, entregue os itens 1 e 2 na hora e a análise em seguida.

## Se a pessoa só quiser conferir uma campanha

Procure pelo nome, publicada e em rascunho. Responda primeiro se aparece e se está rodando; depois conjuntos, orçamento, fim, anúncios, link e prévia. Campanha duplicada costuma trazer nome, data ou arte antiga: compare com o que a pessoa disse que quer e aponte o que não bate.

## Se errar

Diga o que saiu errado, o que foi afetado e o que já corrigiu. A pessoa precisa saber se dinheiro rodou com pixel ou link errado.
