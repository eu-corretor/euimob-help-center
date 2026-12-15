---
title: "Solicitar a assinatura de um documento"
description: "Como montar e enviar uma solicitação de assinatura eletrônica: os documentos, quem assina, o provedor, o prazo e o convite."
secao: assinatura-eletronica
telas: [assinatura-eletronica]
quem: [corretor, gestor]
funcionalidade: assinatura_digital
versao_sistema: "19.0-2026.12"
sidebar:
  order: 3
---

**Caminho:** Assinatura Eletrônica → **Documentos para Assinatura** → **Novo**
**Atalho:** `/painel/assinatura-eletronica`
**Quem faz:** quem tem acesso à Assinatura Eletrônica

> Uma solicitação leva um ou mais documentos a um grupo de assinantes. Todos
> recebem o convite por e-mail ao mesmo tempo e assinam na ordem que quiserem.
>
> Documento emitido pela plataforma? Comece por
> [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/):
> a solicitação já abre com o PDF e os assinantes. Depois siga daqui, do
> passo 3.

---

## Passo a passo

1. Assinatura Eletrônica → **Documentos para Assinatura** → **Novo**
2. **Título**: o nome que os assinantes vão ver, por exemplo *Contrato de
   locação — Apto 101*
3. **Provedor**: a conta por onde o documento sai. Com uma conta só ligada, já
   vem escolhida
4. **Prazo**: até quando dá para assinar. Vem com o prazo padrão da conta e
   vai de amanhã até 90 dias
5. Aba **Documentos** → **Adicionar uma linha** → nome e arquivo. Aceita PDF,
   JPG ou PNG, até 10 MB cada. Cada imagem vira um PDF separado

   ![Solicitação em rascunho, com as abas Documentos, Assinantes e Convite](/imagens/assinatura-eletronica/solicitar-a-assinatura-de-um-documento-1.png)

6. Aba **Assinantes** → **Adicionar uma linha** → escolha o **Contato**. Cada
   um precisa ter, no cadastro, e-mail e nome com sobrenome, sem números
7. Aba **Convite** → ajuste **Assunto** e **Mensagem**, se quiser
8. Botão **Enviar para Assinatura**. A situação passa por **Enviando** e fica
   **Em assinatura**
9. Para acompanhar, veja
   [Acompanhar uma solicitação de assinatura](/assinatura-eletronica/acompanhar-uma-solicitacao/)

Depois de enviada, a solicitação não muda mais: nem documentos, nem
assinantes, nem prazo. Para corrigir, cancele e crie outra.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você anexa uma imagem | Transforma em PDF |
| Você envia | Guarda o nome, o e-mail, o telefone e o CPF de cada assinante como estavam no cadastro naquele momento. Mudar o contato depois não muda a solicitação |
| O provedor recusa o envio | Desfaz o que já tinha ido ao provedor e deixa a solicitação em **Erro**, com o motivo numa faixa vermelha |
| Todos assinam | Guarda os PDFs assinados na solicitação e, se ela nasceu de um documento ou contrato, registra uma nota no histórico dele |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| A lista de **Provedor** está vazia | O gestor precisa ligar a [ClickSign](/assinatura-eletronica/conectar-a-clicksign/) ou a [DocuSign](/assinatura-eletronica/conectar-a-docusign/) |
| *Inclua ao menos um documento para assinatura.* · *Inclua ao menos um assinante.* | Preencha as abas **Documentos** e **Assinantes** |
| *O arquivo … passa de 10 MB.* | Reduza o arquivo ou divida em dois documentos |
| *O arquivo … não é PDF, JPG ou PNG. Converta para PDF antes de enviar.* | Converta para PDF e anexe de novo |
| *Informe o prazo para assinatura.* · *O prazo para assinatura já venceu. Escolha uma nova data antes de enviar.* · *O prazo deve ficar entre amanhã e 90 dias a partir de hoje.* | Ajuste o **Prazo** |
| *O contato … não tem e-mail.* · *O contato … precisa de nome e sobrenome para assinar.* · *O nome do contato … tem números, e o provedor recusa. Corrija o nome no contato antes de enviar.* | Abra o contato, corrija e envie de novo |
| *O provedor … está desabilitado. Peça à gestão para habilitá-lo ou escolha outro.* | Escolha outro **Provedor** ou fale com o gestor |
| *As credenciais do provedor … foram recusadas: …* | A conta da imobiliária no provedor precisa ser ligada de novo. Avise o gestor |
| *Sua imobiliária não tem assinatura eletrônica no plano.* | Fale com o gestor |
| A solicitação ficou em **Erro** | Leia o motivo na faixa vermelha, corrija e clique em **Enviar para Assinatura** de novo. **Voltar a Rascunho** tira o aviso sem enviar |
| *O envio não foi concluído e o provedor não respondeu. Confira no painel do provedor se o envelope chegou a ser criado antes de enviar de novo.* | Entre no painel da ClickSign ou da DocuSign antes de reenviar. Se o documento já está lá, os assinantes receberam o convite: reenviar mandaria outro |
| A solicitação não sai de **Enviando** | O envio travou. Na conferência diária a plataforma passa a solicitação para **Erro** e libera os botões |
| Não consigo mudar nada depois de enviar | A solicitação enviada fica travada. Cancele e monte uma nova |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Ver quem já assinou, reenviar o convite ou cancelar | [Acompanhar uma solicitação de assinatura](/assinatura-eletronica/acompanhar-uma-solicitacao/) |
| Enviar um documento emitido pela plataforma | [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/) |
| O contrato de locação | [Enviar o contrato para assinatura e ativar](/locacao/enviar-para-assinatura-e-ativar/) |
| Corrigir o e-mail ou o nome de um assinante | [Cadastrar um contato](/contatos/cadastrar-um-contato/) |
