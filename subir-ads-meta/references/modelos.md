# Modelos de texto

Troque tudo que está entre `< >`. Entregue cada texto num bloco de código, para a pessoa copiar inteiro.

## Links

- Anúncio: `https://www.facebook.com/adsmanager/manage/ads/edit?act=<CONTA>&selected_ad_ids=<ANUNCIO>`
- Campanha: `https://adsmanager.facebook.com/adsmanager/manage/campaigns?act=<CONTA>&selected_campaign_ids=<CAMPANHA>`
- Anúncios de uma ou mais campanhas: `https://adsmanager.facebook.com/adsmanager/manage/ads?act=<CONTA>&business_id=<EMPRESA>&selected_campaign_ids=<CAMPANHA_1>,<CAMPANHA_2>`

Os links do Gerenciador só abrem para quem tem acesso à conta. A prévia (`fb.me`) é a que serve para mostrar a arte.

## WhatsApp: anúncios publicados

```text
*ADS <ASSUNTO> | <MARCA>*
Prévia: <LINK_PREVIA>
Destino: <LINK_DESTINO>
Pixel: <NOME_PIXEL> (<PIXEL_ID>)
Rodam até <DD/MM às HH:MM> <(em revisão na Meta), se for o caso>

*<NOME DA CAMPANHA>*
Campanha: <LINK_CAMPANHA>
<NOME_DO_ANUNCIO>
• <CONJUNTO>: <LINK_ANUNCIO>
• <CONJUNTO>: <LINK_ANUNCIO>
```

Repita o bloco da campanha para cada uma. O texto deve descrever o estado atual: se algo mudou depois, mande uma versão nova e diga que substitui a anterior.

## WhatsApp: campanha pausada

```text
Pessoal, um aviso sobre a <MARCA>:

A campanha <NOME> aparece como ativa, mas não está rodando: <MOTIVO>.

• <CONJUNTO>: pausado, com data até <DATA> e <SALDO> de saldo.
• <CONJUNTO>: vencido em <DATA>. Para voltar, precisa de nova data e orçamento.

Campanha: <LINK_CAMPANHA>
```

## Prompt da regra automática

Para a pessoa colar num assistente que controla o navegador dela, com o Gerenciador aberto e logado. Entregue **depois** de publicar, porque a regra só enxerga anúncio publicado.

A regra usa horários de meia em meia hora. Para "até 23:59", programe 00:00 do dia seguinte e confira o dia da semana dessa data.

```text
Crie uma regra automática no Gerenciador de Anúncios da Meta para desativar <N> anúncios às <HH:MM> de <DIA DA SEMANA>, <DD/MM/AAAA> (<FUSO>).

1. Abra:
<LINK DOS ANÚNCIOS DAS CAMPANHAS>

2. Vá em Regras > Gerenciar regras e veja se já existe uma regra chamada "<NOME DA REGRA>". Se existir, não crie outra: me avise.

3. Selecione SOMENTE estes <N> anúncios (confira nome e ID):

Campanha <NOME>
<NOME_DO_ANUNCIO>:
- <ANUNCIO_ID> (conjunto <CONJUNTO>)

4. Com os <N> marcados, vá em Regras > Criar regra (regra personalizada) e preencha:
- Nome: <NOME DA REGRA>
- Aplicar a: os <N> anúncios selecionados (não "todos os anúncios ativos")
- Ação: Desativar anúncios
- Condição: Impressões maior que 0
- Período: Vitalício/Máximo
- Programação: Personalizada, só <DIA DA SEMANA>, às <HH:MM>. Confira o fuso da conta.
- Notificação: manter a padrão

5. Antes de salvar, me mostre um resumo da regra (quantidade de anúncios, ação, condição e horário) e espere meu OK.

6. Depois de salvar, abra Regras > Gerenciar regras e confirme que ela está ativa, com <N> anúncios e no horário certo.

Limites:
- Não altere campanhas, conjuntos, orçamentos, datas nem outros anúncios.
- Não desative nenhum anúncio agora.
- Não publique nem descarte rascunhos.
- Se os anúncios não aparecerem, ou se a programação não permitir esse horário, pare e me avise.
```

Lembre a pessoa de apagar a regra depois da data: a programação é semanal e ela rodaria de novo.
