---
title: "Triagem do WhatsApp do corretor"
description: "Como decidir o que fazer com números desconhecidos que escrevem no WhatsApp do corretor: identificar o contato, abrir a oportunidade ou descartar o número pessoal."
secao: whatsapp
telas: [triagem-whatsapp]
quem: [corretor, gestor]
funcionalidade: whatsapp_waha
verificado_em: 2026-12-09
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → **Triagem**
**Atalho:** `/painel/triagem-whatsapp`
**Quem faz:** o corretor dono do número

> A triagem protege a privacidade do corretor. Quando um número que não está
> cadastrado escreve no WhatsApp dele, o sistema não adivinha de quem é: o
> número fica na triagem até o corretor dizer se é um cliente ou um contato
> pessoal, como a família ou os amigos.

---

## Antes de começar

- A triagem só existe no **WhatsApp do corretor** (número pessoal). No número
  da imobiliária, as conversas entram direto e o contato é identificado na
  própria conversa.
- Só o corretor dono do número vê e descarta a triagem do número dele. Nem o
  gestor vê.

## Por que um número cai na triagem

| Motivo | O que quer dizer |
| --- | --- |
| **Número desconhecido** | Nenhum contato da imobiliária tem esse número. A conversa aparece em **Conversas**, mas sem contato |
| **Mais de um contato com o mesmo número** | Dois ou mais contatos têm esse número, e o sistema não sabe qual é. Os **Contatos candidatos** aparecem na triagem |

A tela abre mostrando só as **Pendentes**. Use os filtros **Número
desconhecido** e **Colisão de número** para separar por motivo.

## Identificar o contato (cliente)

Pela tela de Triagem:

1. **WhatsApp → Triagem** → abra o número pendente
2. Leia a **Prévia da mensagem** para saber quem é
3. Clique em **Resolver**. Abre a janela **Identificar contato**
4. Se a janela mostra **Contatos candidatos**, o sistema achou cadastro com
   esse número. Confira se é a pessoa certa antes de escolher. Em **O que
   fazer**, escolha:
   - **Criar um contato**: digite o **Nome do contato**. O número já vai
     preenchido
   - **Vincular a um contato existente**: escolha o **Contato**. Se for um dos
     candidatos, escolha ele
5. Deixe **Abrir lead no funil** marcado para criar a oportunidade junto. Se
   ainda não é uma negociação, desmarque
6. Clique em **Confirmar**

Pela conversa:

1. **WhatsApp → Conversas** → abra a conversa do número. O painel do lado
   mostra *Número sem cadastro*
2. Clique em **Identificar contato** e siga os passos 4 a 6 acima

A triagem passa para **Vinculado** e a conversa ganha o nome do contato.

## Descartar um número pessoal

Para números que não são atendimento, como família e amigos:

1. **WhatsApp → Triagem** → abra o número pendente
2. Clique em **Descartar**

Também dá para descartar pela conversa: no painel do lado, clique em
**Descartar conversa**.

O descarte apaga a conversa do sistema, e as próximas mensagens desse número
não entram mais, nem as que chegam nem as que você manda pelo celular. No
celular, nada muda.

## Desfazer

| Situação | Como desfazer |
| --- | --- |
| Identifiquei como cliente, mas o número é pessoal | Abra o número em **Triagem** (tire o filtro **Pendentes** para ver os vinculados) → **Desvincular**. Ele volta para **Pendente**, a conversa continua e você pode **Descartar** |
| Vinculei ao contato errado | **Desvincular** → **Resolver** de novo e escolha o contato certo |
| Descartei um número que era cliente | Abra o número em **Triagem** (tire o filtro **Pendentes** para ver os descartados) → **Reverter descarte**. Ele volta para **Pendente** |

Ao reverter o descarte, as mensagens que chegaram enquanto o número estava
descartado **não voltam sozinhas**: só as novas entram no sistema. Para trazer
as mais recentes, identifique o contato e use
[Sincronizar uma conversa](/whatsapp/sincronizar-conversa/).

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Um número desconhecido escreve | A conversa aparece em **Conversas** sem contato, e o número entra na triagem |
| O número tem mais de um contato e ainda não tem conversa aberta | A mensagem fica retida na triagem e só entra numa conversa depois que você resolver |
| Alguém da imobiliária cadastra um contato com o número enquanto ele está na triagem | O contato aparece em **Contatos candidatos**, como sugestão. A triagem continua **Pendente** até você confirmar em **Resolver** |
| Alguém cadastra um segundo contato com o mesmo número | O motivo muda para **Mais de um contato com o mesmo número** |
| O telefone de um contato candidato muda ou o contato é apagado | Ele sai dos **Contatos candidatos** |
| Você marca **Abrir lead no funil** | A oportunidade é criada com a mensagem na descrição, e o rodízio da imobiliária escolhe o corretor |

## Se der errado

| Mensagem | O que fazer |
| --- | --- |
| *Esta conversa já tem um contato identificado. Desvincule o contato antes de descartar o número.* | Clique em **Desvincular** e depois em **Descartar** |
| *Somente o dono do número pessoal pode descartar conversas.* | Só o corretor dono do número descarta. Peça a ele |
| *Esta triagem já foi resolvida.* | Outra pessoa ou o sistema já resolveu. Atualize a tela |
| *Escolha o contato dono deste número.* | Em **Vincular a um contato existente**, preencha o **Contato** |
| *Informe o nome do contato a criar.* | Em **Criar um contato**, preencha o **Nome do contato** |
| *O contato pertence a outra imobiliária.* | Escolha um contato da sua imobiliária ou crie um novo |

## Caminhos relacionados

- **WhatsApp → Conversas** (`/painel/conversas-whatsapp`): as conversas do
  número conectado
- [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/)
- [Enviar uma mensagem de WhatsApp](/whatsapp/enviar-uma-mensagem/)
