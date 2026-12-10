---
title: Token de acesso
description: Como o editor se conecta às suas contas de anúncios da Meta. Entre com o Facebook ou traga um token seu, e veja onde o editor guarda o token.
---

O editor se comunica com a Marketing API da Meta por meio de um token de acesso: uma sequência longa de
caracteres que começa com `EAA`. Ele age com as suas permissões, então chega às mesmas contas de anúncios que você
acessa no Gerenciador de Anúncios. Quase nunca você precisa ver o token: o **Log in with Facebook** consegue um e
guarda para você.

## A tela de boas-vindas

Na primeira vez que você abre o editor, depois de sair da conta, ou pelo menu **File → Connect account…**,
uma tela de boas-vindas ajuda você a se conectar. O botão principal é o **Log in with Facebook**. Embaixo dele
ficam um link para a página do token e uma caixa para colar um token, e os outros jeitos ficam em *Other ways to
connect*. Depois de conectar, a tela mostra de quem é o token e um botão para abrir as suas contas de anúncios.

## Entrar com o Facebook (recomendado)

1. Clique em **Log in with Facebook**. O navegador abre o login da Meta.
2. Escolha os negócios, as contas de anúncios e as páginas que o editor pode usar e aprove.
3. A janela do editor volta para a frente, já conectada. O token fica guardado no cofre de senhas do sistema, então
   você continua conectado da próxima vez.

Não é preciso copiar nem colar nada. O login passa pelo app da Meta do próprio editor, o **Offline Ads Editor**,
e pede estas permissões:

| Permissão | Necessária para |
|---|---|
| `ads_read` | Baixar contas, conferir alterações, buscar localizações e interesses |
| `ads_management` | Enviar alterações e criar públicos e conversões personalizadas |
| `business_management` | Listar as contas de anúncios dos seus negócios |
| `pages_show_list`, `pages_read_engagement` | Os nomes e as fotos das páginas em nome das quais os seus anúncios rodam |

O token que você recebe dura cerca de 60 dias. A Meta também pede que você aprove o app de novo a cada 90 dias (a
data de *acesso aos dados*). Quando qualquer um dos dois estiver a 14 dias ou menos do fim, a barra de ferramentas
mostra **⚠ Login ends in N d**: clique nele e entre de novo. Na linha de comando: `mae token connect`.

:::note[Como o token volta para o editor]
Depois que você aprova, a Meta manda o seu navegador para uma página do servidor de login do editor. Essa página
entrega a resposta ao editor no seu próprio computador (`127.0.0.1`). O próprio editor termina o login, e o
servidor de login só estende o token para cerca de 60 dias. Ele não guarda nada. Se não conseguir estender o
token, você fica com um token de 1 a 2 horas, e o editor avisa. Veja
[Privacidade e segurança](/pt-br/reference/privacy/).
:::

### Quando o navegador não alcança o editor

Se você entrar por outro computador, ou se o seu navegador não alcançar o `127.0.0.1`, use a
[página do token](https://offline-ads-editor.lucas1gorgal.workers.dev). Entre nela pelo mesmo app da Meta, copie
o token que ela mostra (cerca de 60 dias) e cole embaixo do botão de login, na tela de boas-vindas. Escolha
**Save** para guardar ou **Use for this session**. Na linha de comando: `Get-Clipboard | mae token set`.

## Outros jeitos de conectar

Você também pode usar um token que você mesmo gera, por exemplo um token de usuário do sistema que nunca expira.

**Um token de usuário do sistema.** No Meta Business Suite, abra *Configurações do negócio → Usuários → Usuários do
sistema*, adicione um usuário do sistema, dê a ele acesso às suas contas de anúncios (e às páginas em nome das quais
os anúncios rodam) e clique em **Gerar novo token**. Selecione o seu app, marque `ads_read` e `ads_management` e
escolha a validade. Para isso você precisa de um app da Meta seu, que você cria uma única vez em
[developers.facebook.com](https://developers.facebook.com/apps/). A Meta muda essas telas com frequência, então os
nomes podem ser um pouco diferentes.

**Colar o token.** Na tela de boas-vindas, ou em **⚙ Settings** (<kbd>Ctrl</kbd>+<kbd>,</kbd>) em *Use a different
access token*, cole o token e clique em **Save** ou em **Use for this session**. Um token usado só na sessão vai
embora quando o editor fecha.

**Conectar pelo navegador.** Em *Other ways to connect*, clique em **Connect via your browser**. O editor abre uma
página que ele mesmo serve no seu computador (`127.0.0.1`), com um botão de um clique chamado
**⚡ Send token to editor**:

1. Arraste esse botão para a barra de favoritos do seu navegador.
2. Abra o [Explorador da Graph API](https://developers.facebook.com/tools/explorer/), escolha o seu app, marque
   `ads_read` e `ads_management` e clique em **Generate Access Token**. Para ele durar cerca de 60 dias, estenda o
   token no [Depurador de Token de Acesso](https://developers.facebook.com/tools/debug/accesstoken/).
3. Nessa página, clique no seu novo favorito **⚡ Send token to editor**. O token vai direto para o editor, que
   confere o token e oferece para salvar.

A página só conversa com o editor no seu próprio computador, e um código de uso único no favorito garante que só o
seu clique entrega um token. Na linha de comando: `mae token connect --bookmark`.

**Um app da Meta seu.** Em **⚙ Settings → Log in with Facebook** você pode colocar o ID do seu app (e, num app
empresarial, o ID da configuração do Login do Facebook para Empresas). Com o secret do app guardado ali também, o
**Log in with Facebook** passa pelo seu app e o editor faz o login inteiro sozinho, sem o servidor de login.

## Onde o token fica guardado

O **Save** guarda o token no cofre de senhas do sistema: o **Gerenciador de Credenciais do Windows**, com o nome
`Meta-Long-Lived-Access-Token`. Não é preciso instalar nada para isso. Quando o editor abre, ele procura um token
nesta ordem:

1. A variável de ambiente `META_ACCESS_TOKEN`.
2. O cofre de senhas.

A variável é verificada primeiro, então ela tem prioridade sobre um token salvo. As variáveis de ambiente ficam em
texto puro no seu perfil do Windows, e qualquer programa que você executar consegue lê-las, por isso o cofre de
senhas é o lugar mais seguro. Em *Where the token is read from*, na janela Settings, você pode usar outro nome de
variável ou de credencial.

:::tip[Para scripts]
O token fica no formato do cofre do Gerenciador de Credenciais do PowerShell SecretManagement
(`SecretManagement.JustinGrote.CredMan`). Scripts que usam esse cofre leem o mesmo token com
`Get-Secret Meta-Long-Lived-Access-Token -AsPlainText`.
:::

Na linha de comando:

```powershell
mae token connect                 # log in with Facebook, then store the token
Get-Clipboard | mae token set     # store the token you copied
mae token status                  # where it comes from, whose it is, permissions, expiry
```

## Testar, sair e excluir

- **Test token** pergunta à Meta a quem o token pertence, por qual app, com quais permissões e quando ele e o
  acesso aos dados dele expiram. A janela Settings mostra um aviso vermelho quando falta `ads_read` ou
  `ads_management` ao token.
- **Log out** faz o editor parar de usar o token. Um token salvo continua salvo para as suas outras ferramentas, e
  **Log in with the stored token** volta a usá-lo.
- **Delete the stored token…** remove o token do cofre de senhas depois de uma confirmação. Todas as ferramentas
  que leem esse token param de funcionar até que um token novo seja salvo.

Linha de comando: `mae token logout`, `mae token login`, `mae token delete --yes`.

## Quando o token para de funcionar

A Meta responde com o erro **190** quando um token expirou, foi revogado ou perdeu o acesso, e o editor avisa isso
no log. Entre com o Facebook de novo, ou passe um token novo ao editor de qualquer uma das formas acima. As suas
contas baixadas e as edições pendentes não são afetadas: elas continuam no seu computador.

O editor nunca mostra o token (a janela Settings mostra os três primeiros caracteres e o tamanho dele), nunca grava
o token em arquivo e só o envia para a Meta (e para o servidor de login enquanto você entra com o Facebook). Veja
[Privacidade e segurança](/pt-br/reference/privacy/).
