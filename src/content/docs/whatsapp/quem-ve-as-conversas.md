---
title: "Quem vê as conversas de WhatsApp"
description: "Quem enxerga cada conversa de WhatsApp no Eu Imob, o que o gestor vê do número do corretor e o que acontece com as conversas quando o corretor sai da imobiliária."
secao: whatsapp
telas: [conversas-whatsapp, contas-whatsapp]
quem: [corretor, gestor]
funcionalidade: whatsapp_waha
verificado_em: 2026-12-09
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → **Conversas**
**Atalho:** `/painel/conversas-whatsapp`
**Quem faz:** consulta para corretor e gestor

> O WhatsApp do corretor é o celular de uma pessoa. Por isso, cada conversa
> aparece só para quem atende aquele cliente, e nem o gestor lê o número
> pessoal de um corretor.

---

## Quem vê cada conversa

| Conversa | Quem vê |
| --- | --- |
| Do **WhatsApp do corretor** | O corretor dono do número e o corretor que atende o cliente, se for outro |
| Do **número da imobiliária**, sem ninguém atendendo | Toda a equipe com acesso ao número da imobiliária |
| Do **número da imobiliária**, com alguém atendendo | Só quem atende |

**Quem atende** o cliente é, nesta ordem:

1. O corretor para quem o atendimento foi transferido. Veja
   [Transferir um atendimento](/whatsapp/transferir-atendimento/)
2. O corretor da oportunidade principal da conversa. Veja
   [Ligar a conversa a uma oportunidade](/whatsapp/oportunidades-da-conversa/)
3. O dono do número

No número da imobiliária, quem responde primeiro ou abre a conversa pelo
contato passa a atender o cliente, e ela some da lista dos outros.

## O que só o dono do número vê

No WhatsApp do corretor, estas telas são só dele, o gestor inclusive:

- A **Triagem** dos números desconhecidos. Veja
  [Triagem do WhatsApp do corretor](/whatsapp/triagem/)
- O descarte de números pessoais, como família e amigos
- A ligação de **Permitir campanhas por este número**

O gestor vê, em **WhatsApp → Configuração → Contas**, quem tem número
conectado e a situação de cada um. Ele não vê as conversas por lá.

## Quando o atendimento muda de mãos

| Quando | O que acontece |
| --- | --- |
| A conversa é transferida | Ela sai da lista de quem atendia e entra na de quem passa a atender |
| O corretor da oportunidade principal muda | O novo corretor passa a ver a conversa |
| Você tenta abrir pelo contato a conversa de um cliente de outro corretor | Aparece *Este cliente já é atendido por ...*. Peça a transferência a ele ou ao gestor |

## Quando o corretor sai da imobiliária

| Quando | O que acontece |
| --- | --- |
| O usuário do corretor é desativado | A conta de WhatsApp dele é arquivada e o número é desconectado do Eu Imob. O celular dele não muda |
| O corretor perde o acesso ao WhatsApp | Ele sai das conversas em que estava |
| Uma conversa fica sem ninguém que possa atender | Ela passa para quem administra o WhatsApp da imobiliária, que atende ou transfere |

Antes de desativar um corretor, transfira os clientes dele para outro
corretor. Assim cada cliente continua com alguém, e o histórico vai junto.

## Dúvidas frequentes

**O gestor consegue ler as conversas do meu WhatsApp?**
Não, a menos que ele atenda um dos seus clientes: aí ele vê só a conversa
desse cliente.

**Se a oportunidade de um cliente do meu número for para outro corretor, ele
vê a conversa?**
Sim. O corretor da oportunidade atende o cliente e passa a ver essa conversa.
As respostas dele continuam saindo do seu número até que alguém transfira o
atendimento.

**Quem transfere vê a conversa depois?**
Não, se ele não atende mais o cliente. A nota da transferência fica na
conversa para quem passa a atender.

## Caminhos relacionados

- [Atender uma conversa de WhatsApp](/whatsapp/atender-uma-conversa/)
- [Transferir um atendimento](/whatsapp/transferir-atendimento/)
- [Quem vê as conversas do número da imobiliária](/whatsapp/quem-ve-o-numero-da-imobiliaria/)
- [O que cada um pode fazer no WhatsApp do corretor](/whatsapp/permissoes-do-whatsapp-do-corretor/)
- [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/):
  desconectar o número
