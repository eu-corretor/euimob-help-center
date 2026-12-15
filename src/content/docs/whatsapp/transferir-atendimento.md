---
title: "Transferir um atendimento"
description: "Como passar uma conversa de WhatsApp e as oportunidades do cliente para outro corretor da imobiliária, e o que muda para o cliente."
secao: whatsapp
telas: [conversas-whatsapp]
quem: [corretor, gestor]
funcionalidade: whatsapp_waha
verificado_em: 2026-12-09
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → **Conversas** → abra a conversa → **Transferir atendimento**
**Atalho:** `/painel/conversas-whatsapp`
**Quem faz:** o corretor que atende a conversa, ou o gestor

> A transferência passa o cliente para outro corretor: a conversa sai da sua
> lista e entra na dele, e as respostas passam a sair do WhatsApp dele.

---

## Antes de começar

- O corretor de destino precisa ter o WhatsApp liberado no usuário dele.
- Se a conversa está no WhatsApp de um corretor, o corretor de destino precisa
  ter o WhatsApp dele cadastrado. Senão, a transferência é recusada.
- As respostas passam a sair do número do corretor de destino. Se o WhatsApp
  dele não estiver **Conectado**, ninguém responde a conversa pelo sistema até
  ele conectar.
- O corretor só transfere as conversas que ele atende. O gestor transfere
  também as dos outros, desde que a conversa apareça na lista dele.

## Passo a passo

1. **WhatsApp → Conversas** → abra a conversa
2. No topo da conversa, clique em **Transferir atendimento** (o ícone de seta)
3. Em **Corretor de destino**, escolha quem vai atender
4. Em **Oportunidades vinculadas**, deixe marcadas as que vão junto. Desmarque
   as que devem continuar com o corretor atual
5. (Opcional) Em **Observação**, escreva o motivo
6. Clique em **Transferir**

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você transfere | O corretor de destino passa a atender a conversa e ela entra na lista dele. Quem atendia antes sai da conversa |
| A oportunidade está marcada | O corretor da oportunidade passa a ser o de destino |
| A oportunidade foi ganha | Ela aparece desmarcada e não vai junto: o negócio fechado continua com quem fechou |
| O corretor de destino tem o WhatsApp conectado | As respostas passam a sair do número dele |
| O WhatsApp do corretor de destino está desconectado | A conversa espera por ele. Quando ele conectar, a primeira resposta já sai do número dele, sem transferir de novo |
| Quem atendia antes tenta responder | Não consegue: a conversa não responde mais pelo número dele |
| O cliente responde no número antigo | A mensagem continua chegando na mesma conversa |
| A transferência termina | Fica uma nota interna na conversa com quem passou, para quem, a troca de número e o motivo. O cliente não vê a nota |

O celular de quem atendia antes continua recebendo as mensagens que o cliente
mandar para ele. Isso o sistema não muda.

## Avise o cliente

Depois da transferência, o cliente passa a receber mensagens de outro número.
Uma boa prática é o corretor de destino se apresentar logo na primeira
mensagem, por exemplo com uma [mensagem da equipe](/whatsapp/mensagens-da-equipe/)
de apresentação.

## Se der errado

| Mensagem | O que fazer |
| --- | --- |
| *... não tem acesso ao WhatsApp e não conseguiria responder ao cliente. ...* | Peça ao gestor para liberar o WhatsApp no usuário do corretor de destino e tente de novo |
| *O corretor escolhido não pertence a esta imobiliária.* | Escolha um corretor da sua imobiliária |
| *Você só pode alterar os atendimentos sob sua responsabilidade.* | A conversa é de outro corretor. Peça a ele ou ao gestor |
| *... não tem WhatsApp pessoal cadastrado. Cadastre o número antes de transferir este atendimento.* | O corretor de destino precisa conectar o WhatsApp dele antes. Veja [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/) |
| *As respostas deste atendimento saem do WhatsApp pessoal de ..., que não está conectado. Conecte o número para responder ao cliente.* | O corretor que atende agora conecta o WhatsApp dele. A próxima resposta já sai do número dele |
| *... atende este cliente, mas não tem WhatsApp pessoal cadastrado. Cadastre o número dele ou transfira o atendimento para quem possa responder.* | A conversa foi transferida para quem não tem WhatsApp cadastrado. Ele conecta o número, ou o gestor transfere a conversa para outro corretor |

## Caminhos relacionados

- [Quem vê as conversas de WhatsApp](/whatsapp/quem-ve-as-conversas/)
- [Ligar a conversa a uma oportunidade](/whatsapp/oportunidades-da-conversa/)
- [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/)
