---
title: "Assistente virtual no WhatsApp da imobiliária"
description: "Como ligar e ajustar o assistente virtual no número oficial da imobiliária, o que ele faz com o cliente e como o corretor assume ou devolve a conversa."
secao: whatsapp
telas: [contas-whatsapp, configuracoes-gerais, conversas-whatsapp, conversas-sdr, pipeline]
quem: [gestor, corretor]
funcionalidade: sdr
verificado_em: 2026-12-15
versao_sistema: "19.0-2026.12"
---

**Caminho:** WhatsApp → Configuração → **Contas** → abra o número da imobiliária
**Atalho:** `/painel/contas-whatsapp`
**Quem faz:** o gestor liga e ajusta. O corretor recebe os clientes

> O assistente virtual é o primeiro atendimento do cliente no WhatsApp oficial
> da imobiliária. Ele responde na hora, a qualquer hora, mostra imóveis
> publicados e, quando o cliente se interessa, passa a conversa para um
> corretor. Ele não fecha negócio, não negocia preço e não marca visita
> sozinho: isso é com o corretor.

---

## Antes de começar

- A imobiliária precisa ter o **Assistente virtual de atendimento (IA)**
  contratado.
- O número da imobiliária precisa estar conectado e ativo. Veja
  [Conversar pelo número da imobiliária](/whatsapp/conversar-pelo-numero-da-imobiliaria/).
- Cada resposta do assistente no WhatsApp usa **créditos de IA** da
  imobiliária. Sem créditos, ele para e passa os clientes para os corretores.
- O assistente só funciona no número da imobiliária. No WhatsApp do corretor
  ele não existe.

## Ligar o assistente (gestor)

1. **WhatsApp → Configuração → Contas** → abra o número da imobiliária
2. Marque **Assistente virtual**
3. Salve

Ligar não manda mensagem para ninguém. O assistente começa a responder na
próxima mensagem de um cliente.

Ao ligar, o sistema cria os templates do assistente e manda para a Meta
aprovar. Eles aparecem em **WhatsApp → Templates**. Enquanto a Meta não aprova,
o assistente responde quem escreve, mas não consegue chamar primeiro os leads
novos.

Se a imobiliária também usa o aplicativo **WhatsApp Business** no celular,
desligue nele a **saudação** e a **mensagem de ausência**. Senão o cliente
recebe duas respostas.

## Ajustar o jeito dele (gestor)

**Configurações → Configurações Gerais** → aba **Assistente virtual**
(`/painel/configuracoes-gerais`):

| Campo | Para quê |
| --- | --- |
| **Nome do assistente** e **Foto do assistente** | Como ele se apresenta. Sem nome, ele diz que é o assistente virtual da imobiliária |
| **Tom no WhatsApp** | **Natural** acompanha o jeito de escrever do cliente. **Formal** fala sempre de forma mais séria |
| **Horário de atendimento** | O que ele informa quando o cliente pergunta. Ex.: *Segunda a sexta, 9h às 18h* |
| **Sobre a imobiliária** | Serviços, regiões, diferenciais. Ele só conta o que está escrito aqui |
| **Mensagens antes de chamar o corretor** | Passando desse número de mensagens do cliente, a conversa vai para um corretor |
| **Corretor padrão** | Quem recebe o cliente quando ninguém mais pode receber |
| **Administração de aluguel**, **Jurídico**, **Administrativo** | Para onde ele indica quem chega com esses assuntos. Em branco, ele passa os contatos da imobiliária |
| **Alto valor na venda** e **Alto valor no aluguel** | A partir desses valores, o cliente vai direto para um corretor. Em branco, não há limite |
| **Primeiro contato com leads novos** | De quais canais ele chama o cliente assim que o lead chega: **Portal imobiliário**, **Facebook Lead Ads**, **Formulário do site** |
| **Abordar a qualquer hora** | Ligado, a primeira mensagem ao lead novo sai na hora em que ele chega. Desligado, espera o **Horário de envio** |
| **Horário de envio** | Horas e dias em que ele pode chamar o cliente por conta própria. Responder quem escreveu, ele responde a qualquer hora |

## O que o assistente faz com o cliente

1. Cumprimenta e pergunta o que o cliente procura: comprar ou alugar, região,
   tipo de imóvel
2. Mostra até 3 imóveis publicados, com foto, preço, principais dados e o link
   do anúncio
3. Se nada serve, oferece opções parecidas ou um pouco acima do valor
4. Quando o cliente gosta de um imóvel, pede o nome, pergunta o melhor dia e
   período para a visita e passa a conversa para um corretor
5. Se o cliente não responde, ele chama de novo algumas vezes, sempre dentro
   do **Horário de envio**, e depois encerra

O cliente pode pedir para não receber mais mensagens a qualquer momento. O
assistente para e não chama mais esse número.

## Quando ele passa o cliente para um corretor

| Quando | O que acontece |
| --- | --- |
| O cliente gosta de um imóvel | Vai para um corretor, com o imóvel na oportunidade |
| O cliente pede para falar com alguém | Vai para um corretor na hora |
| O cliente faz uma proposta ou pede desconto | Vai para um corretor na hora |
| O valor passa do **Alto valor** | Vai para um corretor |
| A conversa passa de **Mensagens antes de chamar o corretor** | Vai para um corretor |
| Acabam os créditos de IA | Vai para um corretor, e o gestor recebe uma tarefa avisando (no máximo uma por dia) |

**Quem recebe**, nesta ordem: o corretor que já atendia esse cliente, o
corretor responsável pelo imóvel, a roleta da imobiliária e, por último, o
**Corretor padrão**. Se nenhum puder, o gestor recebe a tarefa de escolher.

O cliente recebe uma mensagem com o nome do corretor. O corretor recebe a
oportunidade com um resumo da conversa. Se o cliente pediu visita e o corretor
está livre no período, a visita já entra na agenda dele para confirmar.

Se o cliente escrever de novo e o corretor demorar mais de 1 hora para
responder, o assistente avisa o cliente que o corretor já sabe e responde em
breve.

## Assumir ou devolver uma conversa (corretor)

Enquanto o assistente atende, a conversa mostra o ícone de robô na lista e a
equipe não recebe aviso das mensagens.

**Para assumir:**

1. **WhatsApp → Conversas** → abra a conversa
2. Clique em **Assumir**, no topo, e confirme em **Assumir atendimento**

Responder direto na conversa também assume. Nada é enviado ao cliente nesse
momento.

**Para devolver ao assistente:**

1. Abra a conversa
2. Clique em **Passar ao assistente virtual** e confirme

Nada é enviado na hora. Na próxima mensagem do cliente, o assistente responde
em seu nome e devolve a conversa se precisar de um corretor. Só quem atende o
cliente, ou o gestor, pode devolver.

## Pedir para o assistente chamar um cliente (corretor)

Serve para um lead que você cadastrou à mão ou que esfriou:

1. Abra a oportunidade no **CRM**
2. No menu do topo da oportunidade, clique em **Assistente chamar no WhatsApp**

O assistente manda a primeira mensagem na hora, mesmo fora do **Horário de
envio**.

## Quando ele fica calado

O assistente **não** responde quando:

- Um corretor já atende o cliente, ou o assistente já passou esse cliente para
  um corretor
- O cliente tem uma oportunidade aberta com outro corretor
- A conversa está no celular da imobiliária, no aplicativo WhatsApp Business
- O cliente pediu para não receber mais mensagens
- O assistente está desligado ou o número da imobiliária está fora do ar

## Acompanhar as conversas (gestor)

**CRM → Vendas → Assistente virtual** (`/painel/conversas-sdr`) lista todas as
conversas do assistente, do site e do WhatsApp. Use os filtros **Em
atendimento**, **Com o corretor**, **Quentes**, **Pediram visita** e **Querem
anunciar**. Abra uma para ver o que o cliente procura e o **Resumo para o
corretor**.

## Se der errado

| Mensagem ou situação | O que fazer |
| --- | --- |
| O campo **Assistente virtual** não aparece na conta | Só o gestor vê. Confira se o assistente está contratado |
| O assistente não chama os leads novos | Confira em **WhatsApp → Templates** se os templates do assistente foram aprovados pela Meta. Sem template aprovado, o corretor do lead recebe a tarefa *Ligar para o cliente* |
| *O assistente virtual não está ligado neste número.* | O gestor precisa marcar **Assistente virtual** na conta |
| *O WhatsApp oficial não está ativo.* | O número da imobiliária está fora do ar. Avise o gestor |
| *O cliente pediu para não receber mais mensagens.* | O assistente não pode mais chamar esse cliente |
| *O assistente virtual já está atendendo este cliente.* | Nada a fazer: ele já está na conversa |
| O cliente recebe duas respostas ao escrever | Desligue a saudação e a mensagem de ausência no aplicativo WhatsApp Business |

## Caminhos relacionados

- [Conversar pelo número da imobiliária](/whatsapp/conversar-pelo-numero-da-imobiliaria/)
- [Quem vê as conversas do número da imobiliária](/whatsapp/quem-ve-o-numero-da-imobiliaria/)
- [Ligar ou desligar o chat do site](/site/ligar-ou-desligar-o-chat-do-site/):
  o mesmo assistente, no site
- [Transferir um atendimento](/whatsapp/transferir-atendimento/)
