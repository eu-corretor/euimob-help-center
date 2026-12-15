---
title: "Sincronizar uma conversa"
description: "Como trazer para o Eu Imob as mensagens recentes de uma conversa do WhatsApp do corretor que não chegaram ao sistema."
secao: whatsapp
telas: [conversas-whatsapp]
quem: [corretor, gestor]
funcionalidade: whatsapp_waha
verificado_em: 2026-12-09
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → **Conversas** → abra a conversa → painel **Informações do contato** → **Sincronizar conversa**
**Atalho:** `/painel/conversas-whatsapp`
**Quem faz:** quem atende a conversa

> Use quando faltar mensagem no Eu Imob que está no celular, por exemplo depois
> que o número ficou desconectado. O sistema busca no WhatsApp as mensagens
> mais recentes da conversa e grava as que faltam.

---

## Antes de começar

- Funciona só no **WhatsApp do corretor** (número pessoal), e o número precisa
  estar **Conectado**. Veja
  [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/).
- A conversa precisa ter um contato identificado. Se o painel mostrar *Número
  sem cadastro*, identifique o contato primeiro. Veja
  [Triagem do WhatsApp do corretor](/whatsapp/triagem/).

## Passo a passo

1. **WhatsApp → Conversas** → abra a conversa
2. No painel **Informações do contato**, ao lado da conversa, clique em
   **Sincronizar conversa**
3. O botão mostra *Sincronizando conversa...* enquanto busca. Espere voltar a
   **Sincronizar conversa**

As mensagens que faltavam aparecem na conversa, na ordem e com a data em que
foram enviadas no WhatsApp.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você sincroniza | O sistema busca as **10 mensagens mais recentes** da conversa no WhatsApp, as do cliente e as suas, inclusive as que você mandou pelo celular |
| A mensagem já está no sistema | Não é duplicada. Só a data é acertada, se estiver diferente |
| A mensagem tem foto, áudio ou arquivo | O arquivo é baixado logo depois e aparece na conversa em instantes |
| O número está descartado na triagem | Nada é importado. As mensagens de número descartado são sempre ignoradas |

As mensagens mais antigas que as 10 últimas não são trazidas. Se faltar mais do
que isso, elas ficam só no celular.

## Dúvidas frequentes

**Sincronizar uma conversa de número que eu tinha descartado na triagem traz as
mensagens?**
Enquanto o número estiver **Descartado**, não: a sincronização ignora o número,
como acontece com as mensagens que chegam. Para voltar a receber, abra o número
em **WhatsApp → Triagem** (tire o filtro **Pendentes**) e clique em **Reverter
descarte**. O descarte apagou a conversa, então ela só volta quando o número
escrever de novo. Aí identifique o contato e clique em **Sincronizar
conversa**: vêm as 10 mensagens mais recentes, inclusive as que chegaram
enquanto o número estava descartado.

**Mensagens de grupo ou de status entram?**
Não. Só conversas com uma pessoa entram no Eu Imob.

**Posso sincronizar no número da imobiliária?**
Não. No número da imobiliária, o botão não traz nada.

## Se der errado

| Mensagem | O que fazer |
| --- | --- |
| *Não foi possível sincronizar o WhatsApp: ...* | Confira se o número está **Conectado** em **WhatsApp → Configuração → Contas** e tente de novo em alguns minutos. Se repetir, fale com o suporte |
| *Há um envio em andamento nesta conversa. Tente sincronizar de novo em instantes.* | Uma mensagem ainda está saindo. Espere alguns segundos e clique em **Sincronizar conversa** de novo |
| O botão não aparece | A conversa ainda não tem contato. Clique em **Identificar contato** no mesmo painel |

## Caminhos relacionados

- [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/): o que
  acontece com as mensagens quando o número sai do ar
- [Triagem do WhatsApp do corretor](/whatsapp/triagem/): identificar ou
  descartar números desconhecidos
