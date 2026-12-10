---
title: "Enviar uma campanha de WhatsApp"
description: "Como montar e enviar uma campanha de WhatsApp para vários contatos: escolher o número, o público e a mensagem, agendar e acompanhar o envio."
secao: whatsapp
telas: [campanhas-whatsapp, nova-campanha-whatsapp]
quem: [gestor, corretor]
funcionalidade: marketing
verificado_em: 2026-12-09
versao_sistema: "19.0-2026.12"
---

**Caminho:** Marketing → **Campanhas de WhatsApp** → **Nova campanha**
**Atalho:** `/painel/campanhas-whatsapp`
**Quem faz:** quem tem acesso ao Marketing

> A campanha manda a mesma mensagem para vários contatos de uma vez,
> personalizada com o nome de cada um. O envio respeita o horário comercial, o
> limite diário do número e quem pediu para não receber.

---

## Antes de começar

- A imobiliária precisa ter o **Marketing** contratado, além do WhatsApp.
- Escolha o número com cuidado:

| Número | Como envia | Mensagem |
| --- | --- | --- |
| **Número oficial (API da Meta)** | Tudo de uma vez | Só **template aprovado** |
| **Número pessoal** do corretor | Em gotas, com intervalo entre um contato e outro | Template, mensagem da equipe ou texto escrito na hora |

- **Número pessoal tem risco de banimento.** Envio em massa por número pessoal
  é contra os termos do WhatsApp, e a Meta pode bloquear o número para sempre,
  sem aviso. Para campanhas, prefira o número oficial.
- Para usar um número pessoal, o próprio corretor dono do número precisa ligar
  **Permitir campanhas por este número** na conta dele (**WhatsApp →
  Configuração → Contas**). Ninguém liga no lugar dele. O número também precisa
  estar **Conectado**.

## Passo a passo

O assistente tem seis passos. A barra no topo mostra em qual você está. Clique
em **Próximo** para avançar e em **Voltar** para corrigir algo. A campanha fica
salva como rascunho desde o primeiro **Próximo**, e dá para continuar depois
pela lista.

### 1. Conta

1. Digite o **Nome da campanha** (por exemplo, *Lançamento Praia Brava*)
2. Em **De qual número a campanha sai?**, escolha o **Número**. Um número que
   não pode enviar aparece apagado, com o motivo embaixo
3. Se escolher um número pessoal, aparece o aviso **Risco de banimento do
   número**. Marque as três confirmações e clique em **Continuar com o número
   pessoal**, ou clique em **Usar o número oficial**
4. Clique em **Próximo**

### 2. Destinatários

1. Em **Quem entra na campanha**, escolha uma ou mais fontes. Elas se somam:
   - **Tipos de contato**: por exemplo, todos os proprietários
   - **Minhas listas**: as listas salvas da imobiliária
   - **Contatos avulsos**: busque por nome ou celular
2. Confira a aba **Quem recebe**. Cada contato aparece como **Vai receber** ou
   **Fica de fora**, com o motivo
3. Para tirar alguém, clique em **Tirar da campanha**. Para trazer de volta,
   use a aba **Tirados da campanha** → **Incluir de novo**
4. O **Resumo**, ao lado, mostra quantos **Vão receber**
5. (Opcional) Em **Salvar como lista**, dê um nome e clique em **Salvar** para
   reusar esse público depois
6. Clique em **Próximo**

### 3. Mensagem

1. (Opcional) Em **Sobre um imóvel**, escolha um imóvel publicado para usar os
   dados dele na mensagem
2. Escolha a aba da mensagem:
   - **Usar template**: escolha o **Template aprovado** e diga, para cada
     variável, com o que preencher e o que usar **Se faltar**
   - **Usar mensagem da equipe**: escolha a **Mensagem salva**. Ela é copiada
     para a campanha: mudar aqui não muda a mensagem salva
   - **Escrever agora**: escreva até 3 balões. Use **Foto ou arquivo** para
     anexar (o texto vira a legenda) e as setas para mudar a ordem
3. Clique nos botões **+ Nome do cliente**, **+ Primeiro nome**, **+ Link do
   imóvel** etc. para inserir o dado no ponto do cursor
4. Em **Se faltar algum dado**, preencha o texto que entra no lugar quando o
   contato não tem aquele dado
5. (Opcional) Marque **Incluir no fim: “Para não receber mais mensagens,
   responda SAIR.”**
6. (Opcional) Com imóvel escolhido, marque **Enviar a foto de capa do imóvel**
7. Confira a **Prévia no celular**, ao lado. As setas trocam de destinatário
8. Clique em **Próximo**

No número oficial só aparece a aba **Usar template**: a Meta só deixa começar
conversa com template aprovado.

### 4. Quando

1. Em **Quando enviar**, escolha **Enviar agora** ou **Agendar** e preencha
   **Data e hora**
2. No número pessoal, escolha o **Ritmo**:

| Ritmo | Como envia (padrão) |
| --- | --- |
| **Cauteloso** (recomendado) | Uma mensagem a cada 60 a 120 segundos, pausa de 15 min a cada 20 mensagens |
| **Moderado** | Uma mensagem a cada 30 a 60 segundos, pausa de 10 min a cada 30 mensagens |
| **Rápido** (maior risco) | Uma mensagem a cada 15 a 30 segundos, pausa de 5 min a cada 50 mensagens |

3. Confira a **Estimativa**: quando começa e quando deve terminar
4. Clique em **Enviar teste para o meu número** para ver a mensagem chegar no
   seu celular. O teste não conta no limite diário
5. Clique em **Próximo**

### 5. Revisão

1. Confira **Conta**, **Recebem**, **Imóvel**, **Ritmo** e **Previsão**, e a
   prévia ao lado
2. Se aparecer um aviso sobre o limite de envio do número oficial, leia e
   marque **Enviar mesmo assim** para seguir
3. Clique em **Enviar campanha**

### 6. Acompanhamento

A tela mostra o andamento ao vivo: os contadores **Na fila**, **Enviadas**,
**Entregues**, **Lidas**, **Puladas** e **Falharam**, a barra de progresso e a
lista de contatos. Clique num contador para filtrar a lista. Em cada contato,
**Abrir conversa** leva para a conversa no WhatsApp.

A campanha continua mesmo se você fechar a tela. Para voltar a ela, abra a
lista de campanhas e clique em **Continuar**.

- **Pausar**: para o envio. O que já saiu não volta
- **Retomar**: continua de onde parou, sem repetir quem já recebeu
- **Cancelar**: tira da fila tudo o que ainda não saiu

## Mandar uma campanha a partir dos contatos

1. **Contatos** → marque os contatos na lista
2. **Ações** → **Enviar campanha de WhatsApp**
3. O assistente abre com esses contatos já como **Contatos avulsos**

Pelo mesmo menu, **Adicionar à lista…** guarda os contatos numa lista para
campanhas futuras.

## Reaproveitar uma campanha

Na lista de campanhas, clique em **Duplicar**. A cópia leva público, mensagem,
imóvel e ritmo, e abre no passo **Destinatários** para você revisar. O aceite de
risco e o agendamento não vão junto.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Fora do horário comercial (8h às 20h, padrão) | O envio espera e retoma na próxima abertura. A tela mostra *Aguardando horário comercial* |
| O número pessoal chega a 150 contatos em 24 horas (padrão) | O envio para e retoma quando houver folga. A tela mostra *Limite diário do número atingido*. O limite vale para todas as campanhas do mesmo número |
| Duas campanhas usam o mesmo número pessoal | A segunda espera a primeira terminar |
| A campanha começa | O público é congelado: quem entrar no tipo ou na lista depois não recebe |
| O cliente responde *sair* | Ele não recebe mais campanhas, mesmo sem a linha do SAIR na mensagem |
| O número cai durante o envio | As mensagens que não saíram aparecem como **Falharam**, com o motivo *Não saiu* |
| Algo impede o envio no meio do caminho | A campanha é pausada, e o motivo aparece no topo da tela de acompanhamento |

## Por que um contato fica de fora

| Motivo na tela | O que fazer |
| --- | --- |
| *não tem um celular utilizável.* | Corrija o celular no cadastro do contato |
| *pediu para não receber mensagens.* | Nada. A vontade do contato é respeitada |
| *foi descartado na triagem.* | Se o número é de cliente, reverta o descarte. Veja [Triagem do WhatsApp do corretor](/whatsapp/triagem/) |
| *compartilha o celular com outro destinatário.* | Só um dos contatos com o mesmo celular recebe |
| *está numa conversa atendida por outro número da imobiliária.* | Nada. O cliente já é atendido por outro corretor |
| *não tem ... cadastrado.* | Complete o dado no contato ou preencha **Se faltar** no passo Mensagem |
| *tem um dado que o responsável pela campanha não pode ler.* | O responsável pela campanha não tem acesso a esse contato. Fale com o gestor |

## Se der errado

| Mensagem | O que fazer |
| --- | --- |
| *A imobiliária ainda não tem um WhatsApp conectado.* | Conecte um número. Veja [Conectar o WhatsApp do corretor](/whatsapp/conectar-numero-proprio/) |
| *... não autorizou campanhas por este número.* | O corretor dono do número liga **Permitir campanhas por este número** na conta dele |
| *O WhatsApp de ... não está conectado.* | Reconecte o número e tente de novo |
| *A imobiliária não tem este canal de WhatsApp contratado.* | Fale com o suporte para incluir o canal no plano |
| *Antes de enviar pelo número pessoal, aceite o risco de banimento ...* | Volte ao passo **Conta** e marque as três confirmações |
| *A campanha não preencheu as variáveis do template: ...* | No passo **Mensagem**, preencha todas as variáveis do template |
| *Cadastre o seu celular no seu perfil para receber o teste.* | Preencha o celular no seu perfil e clique de novo em **Enviar teste para o meu número** |
| *Não foi possível montar a mensagem. Confira os dados usados na mensagem.* | Revise os dados inseridos na mensagem e os textos **Se faltar** |
| *Esta campanha já saiu do rascunho ...* | A campanha já foi enviada. Acompanhe pela tela de acompanhamento ou use **Duplicar** |

## Caminhos relacionados

- **WhatsApp → Configuração → Contas** (`/painel/contas-whatsapp`): ligar
  **Permitir campanhas por este número**
- [Mensagens da equipe](/whatsapp/mensagens-da-equipe/): textos prontos que
  podem virar campanha
- [Triagem do WhatsApp do corretor](/whatsapp/triagem/)
