# Ferramentas da Meta: uso e erros conhecidos

Observado em uso real em dezembro de 2026. A Meta muda essas ferramentas; se a descrição atual da ferramenta disser outra coisa, siga a descrição.

## Em toda chamada

- `client_conversation_id`: 20 letras e números aleatórios, criado uma vez por conversa e repetido em todas as chamadas. Não reaproveite o de outra conversa.
- `client_model`: o ID do modelo em uso.
- `advertiser_job`: `create_and_launch_new_ads` para subir anúncio.
- Se as ferramentas estiverem adiadas, carregue de uma vez as que vai usar.

## Qual ferramenta para quê

| Preciso de | Ferramenta |
|---|---|
| Contas do login | `ads_get_ad_accounts` |
| Campanhas, conjuntos, anúncios | `ads_get_ad_entities` com `level` |
| Rascunhos | a mesma, com `object_state=draft` (sem filtros) |
| Pixels | `ads_get_datasets` |
| Página, link, botão, UTMs de um anúncio | `ads_get_creatives`, pedindo `url_tags` e `instagram_branded_content` em `fields` |
| Vídeos e imagens da conta | `ads_get_ad_videos`, `ads_get_ad_images` |
| Enviar mídia | `ads_create_upload_url`; se recusar, `ads_creative_upload_media` com `LOCAL_FILE` |
| Criativo | `ads_create_creative` |
| Anúncios (até 5 por chamada) | `ads_create_ads` |
| Prévia | `ads_get_ad_preview` |
| Editar rascunho ou pausar | `ads_update_entity` |
| Publicar ou reativar | `ads_activate_entity` |
| Erros | `ads_get_errors` |

Anúncios de uma campanha: filtre por `campaign.id` com `IN`. Os de um conjunto: `adset.id` com `IN`. Se vier `next_cursor`, há mais páginas.

A leitura de rascunhos pode ser enorme. Filtre por `object_ids` ou resuma o arquivo salvo por script: id, tipo, nome, `source`, validação e erros. `source` igual a `mcp_campaign_creation` veio de uma ferramenta como esta; outros valores vieram do Gerenciador. Confira pelos IDs que você criou, não só pelo `source`.

## Rastreamento

`tracking_specs` de cada anúncio, como texto JSON:

```
[{"action.type":["offsite_conversion"],"fb_pixel":["<PIXEL_ID>"]}]
```

Isso é diferente do pixel de otimização do conjunto (`promoted_object`). Não altere o do conjunto sem pedido.

A leitura de anúncios publicados não devolve o rastreamento. Confira no rascunho, antes de publicar. Num anúncio feito por outra pessoa, diga que não dá para ver por aqui e onde olhar: Gerenciador, anúncio, seção Rastreamento.

## Pixel na página

1. Abra a página no navegador e procure o ID do pixel no código e nos pedidos de rede.
2. Se houver `GTM-XXXX`, baixe `https://www.googletagmanager.com/gtm.js?id=GTM-XXXX` e procure `fbq("init"`.
3. Se nada aparecer, veja os iframes. Sites montados em construtores costumam pôr a página real, com o pixel, dentro de um:

```js
const out=[];
for(const f of document.querySelectorAll('iframe')){
  let t='';
  try{t=f.srcdoc||f.contentDocument?.documentElement.outerHTML||''}catch(e){}
  if(t.length<200&&f.src){try{t=await fetch(f.src).then(r=>r.text())}catch(e){t='falhou: '+e.message}}
  out.push({src:(f.src||'').slice(0,160),fbq:(t.match(/fbq\([^)]{0,120}\)/g)||[]).slice(0,12)});
}
JSON.stringify(out,null,1)
```

Achar o ID no código mostra que está instalado, não que está disparando. O `last_fired_time` do pixel na lista da conta ajuda a completar. Um pixel no Tag Manager também pode não disparar naquela página. Se não deu para confirmar, diga isso em vez de afirmar que falta.

## Erros conhecidos

| Sintoma | Causa e saída |
|---|---|
| `ads_create_upload_url`: "being gradually rolled out" | A Meta ainda não liberou para a conta. Não é o arquivo nem o computador. Use o uploader. |
| Uploader parado em 99% | O arquivo pode já ter chegado. Consulte os vídeos ou imagens da conta. |
| 3858139 "Campaign is not eligible" | A campanha não aceita horário por anúncio (visto em tráfego). `ads_update_entity` com `{"ad_schedule_end_time":null}` e use regra ou tarefa. |
| 3867050 "Cannot use Custom Audience sharing" | O conjunto usa público de um parceiro e exige anúncio de parceria com esse perfil. Deixe de fora e avise. |
| Vídeo ainda processando | Espere `video_status` virar `ready`. |

## Publicar, pausar e reativar

- **Publicar rascunhos:** `ads_activate_entity` com `object_ids` listando exatamente os aprovados. Volta `PUBLISHING`; releia ao vivo, no máximo três vezes, com pausa entre elas.
- **Pausar algo no ar:** `ads_update_entity` só com `{"status":"PAUSED"}`. Vale na hora. Não chame `ads_activate_entity` depois, porque isso religa.
- **Reativar conjunto ou campanha:** `ads_activate_entity` com o ID, sem `object_ids`. Antes, veja se há rascunho naquele mesmo conjunto ou campanha, porque ele seria publicado junto.
- Mudar rastreamento ou criativo de anúncio publicado manda de volta para revisão.
- `IN_PROCESS` e `PENDING_REVIEW` são normais logo após publicar. Não diga que está rodando antes de `ACTIVE`.

## Orçamento

Os valores lidos já vêm na moeda da conta. Os enviados vão na menor unidade: R$ 50 é 5000. Orçamento total é distribuído até o fim do **conjunto**, então um anúncio que para antes deixa saldo.

## Arte por posicionamento

Para feed e stories com imagens diferentes, use `placement_customizations` em `ads_create_creative` e gere uma prévia de cada formato.

## Tarefa agendada como reserva

Se houver ferramenta de tarefas agendadas, crie uma execução única com data, hora e fuso. O texto precisa se bastar: conta, IDs, nomes, a ação (só pausar o que ainda estiver ativo), o que não tocar e como conferir. Avise que ela só roda com o app aberto e o computador ligado, sem dormir e com internet. Só a crie com o OK da pessoa.
