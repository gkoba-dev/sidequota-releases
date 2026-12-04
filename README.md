# SideQuota

Mostra, na borda da tela, quanto você já usou dos limites do **Codex**, do **Claude Code** e do **Antigravity**. Ele lê o uso das ferramentas em que você já entrou neste computador: não pede senha, não envia prompts e não muda nada na sua assinatura.

## Instalar (Windows)

1. Aceite o convite do GitHub para este repositório (chega por e-mail) e, logado no GitHub, baixe o `SideQuota-Setup-x.y.z.exe` mais recente em [Releases](../../releases/latest). Depois de instalado, o app se atualiza sozinho; você não precisa voltar aqui.
2. Abra o arquivo. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo** (o app ainda não tem certificado de assinatura).
3. Pronto: não precisa de administrador. O SideQuota abre sozinho e passa a iniciar com o Windows.

## Primeiro uso

O painel abre com a lista das ferramentas encontradas no seu computador. Marque as que quer acompanhar e clique em **Concluir**.

Se alguma aparecer como "Não encontrado", entre nela antes:

| Ferramenta | O que precisa |
|---|---|
| Codex | App ou CLI do Codex instalado e conectado à sua conta ChatGPT |
| Claude Code | Claude Code instalado e `claude auth login` feito (assinatura, não chave de API) |
| Antigravity CLI | `agy` instalado e conectado |
| Antigravity IDE | IDE instalado; o uso só atualiza com ele aberto |

Depois clique em **Verificar de novo**. Para mudar a lista mais tarde: ícone do SideQuota na bandeja → **Configurar provedores…**

## No dia a dia

- O SideQuota fica como uma barrinha na borda direita da tela; passe o mouse para abrir.
- O número grande é o limite mais usado da ferramenta principal; clique numa linha do rodapé para trocar a principal.
- Quando houver versão nova, aparece **"Versão x.y.z pronta · Reiniciar"**. Clique quando for conveniente.

## Problemas?

Ícone na bandeja → **Copiar diagnóstico**, e cole a mensagem para quem te passou o app.
