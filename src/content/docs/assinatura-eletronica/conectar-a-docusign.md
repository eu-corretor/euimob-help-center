---
title: "Conectar a DocuSign"
description: "Como ligar a conta da imobiliária na DocuSign ao Eu Imob, autorizando os envios pela própria DocuSign, em teste ou em produção."
secao: assinatura-eletronica
telas: [provedores-assinatura]
quem: [gestor]
funcionalidade: assinatura_digital
versao_sistema: "19.0-2026.12"
sidebar:
  order: 2
---

**Caminho:** Assinatura Eletrônica → Configuração → **Provedores** → **Novo**
**Atalho:** `/painel/provedores-assinatura`
**Quem faz:** gestor da Assinatura Eletrônica

> Os documentos saem da **conta da imobiliária** na DocuSign e são cobrados
> por ela, direto pela DocuSign. Não há token para copiar: você entra na
> DocuSign e autoriza o Eu Imob a enviar em nome da conta.

---

## Passo a passo

1. Assinatura Eletrônica → Configuração → **Provedores** → **Novo**
2. **Nome**: como a equipe vai reconhecer a conta, por exemplo *DocuSign da
   imobiliária*
3. **Provedor**: DocuSign
4. **Prazo padrão (dias)**: o prazo que já vem sugerido em cada solicitação
   nova, de 1 a 90 dias
5. No alto, escolha a situação **antes** de conectar: **Produção** para valer,
   ou **Teste (sandbox)** para experimentar. Cada uma autoriza num servidor
   diferente da DocuSign
6. Salve. Aparece uma faixa vermelha com *Conecte a conta da imobiliária pelo
   botão Conectar DocuSign.* e **Credenciais** fica **Inválidas**. É o
   esperado: a conta ainda não foi conectada

   ![Provedor DocuSign antes de conectar, com a faixa vermelha e o botão Conectar DocuSign](/imagens/assinatura-eletronica/conectar-a-docusign-1.png)

7. Botão **Conectar DocuSign**. A plataforma leva você à DocuSign
8. Entre com a conta da imobiliária e autorize os envios. Em **Teste**, use a
   conta de desenvolvedor da DocuSign
9. A DocuSign devolve você à tela do provedor. Confira **Conta DocuSign**, com
   o nome da conta, e **Credenciais**: **Válidas**. A faixa fica verde

A imobiliária tem um provedor DocuSign só. Para passar de teste para
produção, mude a situação no mesmo cadastro e conecte de novo, agora com a
conta de produção.

## Teste ou produção

| Situação | O que significa |
| --- | --- |
| **Teste (sandbox)** | Os documentos vão para o ambiente de testes da DocuSign, com a conta de desenvolvedor. Não têm validade jurídica |
| **Produção** | Vale de verdade e é cobrado pela DocuSign |
| **Desabilitado** | Ninguém envia solicitação nova por esta conta. As que já foram enviadas continuam sendo acompanhadas |

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você autoriza na DocuSign | Guarda a conexão e mostra *Conta DocuSign … conectada.* |
| O tempo passa | Renova a autorização sozinha. Você não precisa conectar de novo |
| Alguém assina, recusa ou o prazo vence | Fica sabendo pela DocuSign. Quando confere por conta própria, é no máximo uma vez a cada 15 minutos por solicitação, e uma vez por dia para o que ficou parado |
| A DocuSign recusa a conexão num envio | Marca as credenciais como **Inválidas** e abre uma atividade para a gestão |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| Não vejo o botão **Conectar DocuSign** | O provedor está **Desabilitado**. Escolha **Teste (sandbox)** ou **Produção** no alto |
| Não vejo o menu **Configuração** | Só o gestor da Assinatura Eletrônica conecta a conta |
| *Esta imobiliária já tem este provedor configurado.* | Já existe um provedor DocuSign. Abra o que existe, em vez de criar outro |
| *A conexão com a DocuSign ainda não foi habilitada pela plataforma. Fale com o suporte.* | A DocuSign ainda não está liberada. Fale com o suporte, ou use a [ClickSign](/assinatura-eletronica/conectar-a-clicksign/) |
| Voltei da DocuSign e a faixa vermelha ainda diz *Conecte a conta da imobiliária pelo botão Conectar DocuSign.* | A autorização foi cancelada ou negada na DocuSign. Clique em **Conectar DocuSign** de novo e autorize |
| Voltei da DocuSign e a faixa vermelha traz outra mensagem | A DocuSign recusou a conexão: a faixa traz o motivo. Em geral, a conta usada não é a do ambiente escolhido (teste × produção) |
| *Este provedor tem solicitações de assinatura registradas e não pode ser excluído. Use Desabilitar para impedir envios novos.* | Mude a situação para **Desabilitado**, no alto |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Usar a ClickSign no lugar, ou junto | [Conectar a ClickSign](/assinatura-eletronica/conectar-a-clicksign/). Com as duas contas ligadas, quem envia escolhe o **Provedor** em cada solicitação |
| Enviar o primeiro documento | [Solicitar a assinatura de um documento](/assinatura-eletronica/solicitar-a-assinatura-de-um-documento/) |
