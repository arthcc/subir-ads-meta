# subir-ads-meta

Skill para o Claude que sobe anúncios no Meta Ads (Facebook e Instagram), do arquivo até a publicação, em qualquer conta de anúncios que você acesse.

## O que faz

1. Conecta a Meta ao Claude, se ainda não estiver conectada.
2. Olha a arte e anota datas, horários e site.
3. Acha a conta, as campanhas e o que está pausado, vencido ou sem saldo.
4. Confere o pixel, o site de destino e se a mídia já está em uso.
5. Cria os anúncios em rascunho, no padrão de nomes da conta, e programa o fim.
6. Mostra a prévia e só publica depois do seu OK.
7. Entrega os links para o WhatsApp, um relatório do que subiu e recomendações.

## Instalar

### Jeito fácil: peça para o Claude

Abra o **Claude Code** (a aba Code do app do Claude ou o terminal) e cole:

```text
Instala pra mim a skill deste repositório: https://github.com/arthcc/subir-ads-meta

1. Clone numa pasta temporária e leia o SKILL.md e a pasta references. Me diga em poucas linhas o que ela faz e se viu algo estranho.
2. Copie a pasta subir-ads-meta para ~/.claude/skills/ (crie se não existir). Se já houver uma versão instalada, me avise antes de substituir.
3. Confira se o SKILL.md está em ~/.claude/skills/subir-ads-meta/ e apague só a pasta temporária que você criou.
4. Depois siga o references/configuracao.md para conectar a Meta ao Claude, um passo por vez. O login eu faço na tela da Meta.
5. No final, liste as contas de anúncios que eu acesso, sem criar nem mudar nada.
```

O mesmo prompt serve para atualizar.

### Chat do Claude, sem o Claude Code

Ali o Claude não instala skills sozinho. Baixe [`subir-ads-meta.skill`](subir-ads-meta.skill) e envie nas configurações, em Skills. Em conta de empresa, o administrador pode precisar liberar.

## Usar

Na primeira vez:

> Quero conectar a Meta ao Claude

Depois, mande o vídeo ou a imagem e peça:

> Sobe esse vídeo nas campanhas gerais da [marca], encerra dia 24

## Bom saber

- Cada pessoa entra com o próprio Facebook e só vê as contas que já pode acessar. Este repositório não contém senhas, tokens nem dados de contas.
- Publicar anúncio gasta dinheiro. A skill pede confirmação antes, mas confira a prévia, o destino e o fim.
- Usa o conector oficial da Meta, `https://mcp.facebook.com/ads`. Este projeto não é da Meta nem da Anthropic.

## Atualizar

No Claude Code, cole o prompt de instalação de novo. No chat, baixe o `.skill` atual e envie no lugar do anterior.
