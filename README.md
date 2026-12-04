# SideQuota: instalação

O SideQuota mostra, numa barrinha na borda da tela, quanto você já usou dos limites das suas assinaturas de IA no
Windows: Codex, Claude Code e Antigravity. Você vê a porcentagem usada da janela de 5 horas e da semana, quando cada
uma renova e, no Claude, os créditos extras, sem abrir nenhum site.

Você instala uma vez. Depois disso, o próprio aplicativo recebe as versões novas.

**[Baixar a versão mais recente](../../releases/latest)** (arquivo `SideQuota-Setup-<versão>.exe`)

Este repositório é privado: para baixar, aceite o convite que chegou no seu e-mail e entre no GitHub com a conta
convidada.

## Antes de instalar

- Windows 10 ou 11, 64 bits.
- Pelo menos uma ferramenta instalada e com login na **sua** conta. O SideQuota não tem conta própria: ele lê o uso
  pela sessão que essas ferramentas já têm.
  - **Claude Code** (com assinatura do Claude; chave de API não tem esses limites): no PowerShell,
    `irm https://claude.ai/install.ps1 | iex` e depois `claude auth login`.
  - **Codex** (conta ChatGPT): o aplicativo do Codex, ou, com o Node.js instalado, `npm install -g @openai/codex` e
    depois `codex login`.
  - **Antigravity**: o CLI `agy` com login feito, e/ou o Antigravity IDE. O uso do IDE só atualiza com ele aberto.
  - Se algum desses comandos mudar, siga a instrução de instalação oficial do provedor.

## Instalar

1. Em **Releases**, abra a versão mais recente e baixe `SideQuota-Setup-<versão>.exe`.
2. Abra o arquivo. O instalador não tem assinatura digital, então o Windows pode mostrar
   **"O Windows protegeu o computador"**. Clique em **Mais informações** e depois em **Executar assim mesmo**.
   Se a TI da empresa bloquear o arquivo, avise quem te passou o link.
3. O instalador roda sozinho, só para o seu usuário, sem pedir administrador, e abre o SideQuota ao terminar.
4. Depois disso ele inicia junto com o Windows. Para abrir manualmente, procure **SideQuota** no menu Iniciar.

## Primeiro uso

1. Na primeira abertura, o painel mostra as ferramentas encontradas no seu computador. Marque as que quer
   acompanhar e clique em **Concluir**. Se alguma estiver como **Não encontrado**, instale e faça login nela e
   clique em **Verificar de novo**.
2. Depois o SideQuota vira uma barrinha fina na **borda direita** do monitor onde está o mouse. A altura da tinta é o
   uso da ferramenta principal. Passe o mouse sobre ela para abrir o painel; tire o mouse para fechar.
3. O número grande é o limite mais usado da ferramenta principal. Clique numa linha do rodapé para trocar a
   principal. Vermelho e amarelo indicam que um limite está perto do fim.

Para mudar as ferramentas depois: ícone do SideQuota na bandeja (perto do relógio) → **Configurar provedores…**

## Atualizações

O aplicativo procura versões novas ao abrir e a cada 4 horas. Quando encontra uma, baixa em segundo plano e confere
se o arquivo chegou íntegro. Depois aparece no painel o aviso **Versão <versão> pronta · Reiniciar**:

- **Reiniciar** instala agora e reabre o SideQuota.
- Se você ignorar o aviso, a versão nova é instalada quando você fechar o aplicativo.

No ícone da bandeja você vê a versão instalada e pode usar **Procurar atualizações** para procurar na hora. Suas
escolhas (tema, ferramentas, principal) continuam depois da atualização.

## Dados e privacidade

- O aplicativo roda no seu computador. Suas escolhas ficam em `%APPDATA%\sidequota`.
- O SideQuota não tem servidor próprio e não envia nada para quem distribuiu o app. Para mostrar o uso, ele consulta
  cada provedor com a sessão que você já tem: o Claude pela sessão do Claude Code, o Codex e o Antigravity pelos
  próprios programas. Ele só lê o uso: não envia prompts, não cria pedidos aos modelos, não copia suas credenciais
  e não muda nada na sua assinatura.
- Fora isso, ele acessa a internet só para procurar atualizações neste repositório.

## Desinstalar

Abra **Configurações do Windows → Aplicativos → Aplicativos instalados → SideQuota → Desinstalar**. A inicialização
com o Windows é removida junto. Suas escolhas em `%APPDATA%\sidequota` são mantidas; apague essa pasta se não for
reinstalar.

## Problemas comuns

| Situação | O que fazer |
| --- | --- |
| "O Windows protegeu o computador" | **Mais informações → Executar assim mesmo** (instalador sem assinatura digital) |
| Não acho o SideQuota na tela | Ele fica na borda direita do monitor onde está o mouse. Ou clique no ícone da bandeja → **Expandir / Recolher** |
| Ferramenta "Não encontrado" | Instale e faça login nela, abra a bandeja → **Configurar provedores…** → **Verificar de novo** |
| "Falha ao atualizar" ou "sem conexão" | Faça login de novo na própria ferramenta (`claude auth login`, `codex login`, `agy`) e clique em atualizar no painel |
| Antigravity IDE "sem conexão" | O uso do IDE só é lido com o Antigravity IDE aberto |
| "Não foi possível procurar atualizações" | Sem internet ou GitHub bloqueado pela rede da empresa; o aplicativo tenta de novo depois |
| Outra coisa | Bandeja → **Copiar diagnóstico** e cole a mensagem para quem te passou o app (não inclui e-mails nem senhas) |

---

Este repositório guarda só os instaladores do SideQuota; o aplicativo instalado consulta as Releases daqui para se
atualizar.
