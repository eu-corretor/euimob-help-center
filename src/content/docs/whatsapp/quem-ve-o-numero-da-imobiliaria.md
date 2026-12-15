---
title: "Quem vê as conversas do número da imobiliária"
description: "Quem enxerga cada conversa do WhatsApp oficial da imobiliária, como uma conversa passa a ter dono e o que muda quando alguém assume ou transfere o cliente."
secao: whatsapp
telas: [conversas-whatsapp]
quem: [corretor, gestor]
funcionalidade: whatsapp_meta
verificado_em: 2026-12-15
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → **Conversas**
**Atalho:** `/painel/conversas-whatsapp`
**Quem faz:** consulta para corretor e gestor

> O número da imobiliária é da empresa, não de uma pessoa. Enquanto ninguém
> cuida do cliente, a equipe toda vê a conversa. Quando alguém começa a
> atender, a conversa fica só com essa pessoa.

---

## Quem vê cada conversa

| Situação da conversa | Quem vê |
| --- | --- |
| Cliente novo, ninguém atende ainda | Todos da equipe com o **WhatsApp (API oficial)** liberado |
| Alguém já atende o cliente | Só quem atende |
| Ninguém da equipe tem o WhatsApp oficial liberado | O gestor |

O corretor que não tem o **WhatsApp (API oficial)** liberado não vê as
conversas do número da imobiliária, nem as de cliente novo.

## Como a conversa passa a ter dono

Quem atende o cliente é, nesta ordem:

1. Quem recebeu o cliente por transferência, ou quem respondeu primeiro, ou
   quem mandou a primeira mensagem pelo botão **WhatsApp**
2. O corretor da oportunidade principal da conversa. Veja
   [Ligar a conversa a uma oportunidade](/whatsapp/oportunidades-da-conversa/)

Ou seja: **quem responde primeiro fica com o cliente**. A conversa some da
lista dos colegas na hora.

## Quando a imobiliária usa a assistente virtual

| Quando | Quem vê |
| --- | --- |
| A assistente está conversando com o cliente | A equipe vê a conversa, mas não recebe aviso das mensagens |
| A assistente passa o cliente para um corretor | Só o corretor que recebeu |

## Quando a conversa está no celular da imobiliária

Se a imobiliária também usa o aplicativo **WhatsApp Business** com o mesmo
número, uma conversa que alguém atende pelo celular fica **travada** no
sistema:

- A equipe não é avisada das mensagens dessa conversa
- Ninguém responde por ela no sistema até alguém clicar em **Assumir**
- Quem clica em **Assumir** passa a atender o cliente pelo sistema

Só o gestor vê o botão **Liberar para a assistente**, que deixa a assistente
virtual voltar a atender esse cliente.

## Quando o atendimento muda de mãos

| Quando | O que acontece |
| --- | --- |
| Alguém transfere a conversa | Ela sai da lista de quem atendia e entra na de quem passa a atender |
| O corretor da oportunidade principal muda | O novo corretor passa a ver a conversa, se ninguém tiver assumido o cliente antes |
| Você tenta escrever pelo contato para um cliente de outro corretor | Aparece *Este cliente já é atendido por ...*. Peça a transferência a ele ou ao gestor |
| O corretor perde o acesso ao WhatsApp ou sai da imobiliária | As conversas dele voltam para a equipe ou para o gestor |

## Dúvidas frequentes

**Respondi um cliente sem querer. Como devolvo para a equipe?**
Transfira a conversa para o corretor certo. Veja
[Transferir um atendimento](/whatsapp/transferir-atendimento/).

**O cliente vê o nome de quem está respondendo?**
Não. Para o cliente, todas as mensagens saem do mesmo número, o da
imobiliária.

**Se o corretor sair da imobiliária, as conversas se perdem?**
Não. O histórico fica no sistema, porque o número é da imobiliária.

## Caminhos relacionados

- [Conversar pelo número da imobiliária](/whatsapp/conversar-pelo-numero-da-imobiliaria/)
- [Quem vê as conversas de WhatsApp](/whatsapp/quem-ve-as-conversas/): as
  regras do WhatsApp do corretor
- [Transferir um atendimento](/whatsapp/transferir-atendimento/)
