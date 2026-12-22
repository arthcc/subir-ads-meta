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

**No app do Claude ou em claude.ai:** baixe [`subir-ads-meta.skill`](subir-ads-meta.skill), abra as configurações, vá em Skills e envie o arquivo. Em conta de empresa, o administrador pode precisar liberar.

**No Claude Code:**

```bash
git clone https://github.com/arthcc/subir-ads-meta.git && mkdir -p ~/.claude/skills && cp -R subir-ads-meta/subir-ads-meta ~/.claude/skills/
```

Depois comece uma conversa nova.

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

Baixe o `.skill` de novo e envie no lugar do anterior. No Claude Code, rode `git pull` na pasta clonada e copie a pasta `subir-ads-meta` outra vez.
