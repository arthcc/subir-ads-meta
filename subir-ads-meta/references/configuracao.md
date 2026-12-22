# Configuração inicial: ligar a Meta ao Claude

Use quando não houver ferramentas `ads_`, quando o login falhar ou quando a pessoa pedir para configurar. Conferido em dezembro de 2026 na documentação da Meta e da Anthropic; se uma tela estiver diferente, siga a tela e os links do fim.

Guie **um passo por vez**, esperando a pessoa confirmar. Quem faz o login e aprova as permissões é ela, na tela da Meta. Nunca peça senha, código de verificação ou token no chat: a conexão normal não precisa de nada disso.

## 1. Ver o que já existe

Procure uma ferramenta terminada em `ads_get_ad_accounts`.

- **Existe:** vá para o passo 3.
- **Existe, mas pede login:** a pessoa reconecta nos conectores do Claude.
- **Não existe:** passo 2.

## 2. Conectar

O servidor oficial é da própria Meta: `https://mcp.facebook.com/ads`. Outros conectores "Meta Ads" são de terceiros e passam os dados por outra empresa; não os indique como se fossem o oficial. Não é preciso criar app de desenvolvedor.

**Claude no computador ou no navegador (mais fácil, vale também para o Claude Code no app):**

1. Abra as configurações do Claude e vá em **Conectores**.
2. Procure o conector da Meta (pode aparecer como "Facebook MCP") e confira que o endereço é de `mcp.facebook.com`. Se não achar, adicione um conector personalizado com `https://mcp.facebook.com/ads`.
3. Clique em **Conectar**. Abre a tela da Meta.
4. Entre com o Facebook **que tem acesso às contas de anúncios** e aprove as permissões.
5. Comece uma conversa nova, para as ferramentas carregarem.

**Plano Team ou Enterprise:** um proprietário adiciona o conector em Configurações da organização, Conectores. Depois cada pessoa conecta com o próprio login.

**Plano gratuito:** permite um só conector personalizado.

**Claude Code no terminal:** o comando abaixo adiciona o servidor como conector da conta Claude.

```bash
claude mcp add --web meta-ads https://mcp.facebook.com/ads
```

Se essa opção não existir na versão instalada, use o caminho pelos conectores.

## 3. Testar sem mexer em nada

Só leitura:

1. Liste as contas de anúncios. Mostre nome e situação, e pergunte com quais a pessoa trabalha.
2. Na conta escolhida, veja se está ativa e consultável, e se há campanhas, pixels e página.
3. Resuma numa tabela curta: conta, situação, campanhas ativas, pixels usados.

Escrita só se confirma na prática. Não crie nada só para testar; o primeiro rascunho de verdade mostra.

## 4. Se algo faltar

| Sintoma | O que fazer |
|---|---|
| Nenhuma conta aparece | Provavelmente entrou com outro Facebook, ou o login não tem acesso à conta. Desconecte e conecte com o certo, ou peça acesso a quem administra o portfólio empresarial. |
| Falta uma conta específica | Quem administra precisa dar acesso a ela no Gerenciador de Negócios. |
| Lê, mas não cria | O acesso é só de análise, a permissão de gerenciar anúncios não foi aprovada, ou a empresa bloqueou a ação para agentes. Reconecte aprovando tudo; se seguir, fale com o administrador. |
| Página ou Instagram não aparece | Falta acesso à página ou o Instagram não está ligado a ela. |
| "Being gradually rolled out" | Função ainda não liberada para a conta. Não é erro de configuração. |

## 5. Limites de segurança (opcional)

Explique em uma linha: com a conexão, o Claude pode criar e publicar anúncios, então esta skill sempre pede OK antes de gastar. Quem administra a empresa pode, onde a Meta já liberou, criar regras nas configurações do Business Suite que barram ações de agentes, como aumento de orçamento acima de um valor. É uma decisão do administrador; só sugira.

## Fontes

- Meta, conexão sem app próprio: https://www.facebook.com/business/help/1456422242197840
- Meta, servidor e permissões: https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started
- Claude, conectores: https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp
