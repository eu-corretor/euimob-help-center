---
title: "Acompanhar uma solicitação de assinatura"
description: "Como ver quem já assinou, entender as situações da solicitação, reenviar o convite, cancelar e baixar os PDFs assinados."
secao: assinatura-eletronica
telas: [assinatura-eletronica]
quem: [corretor, gestor]
funcionalidade: assinatura_digital
versao_sistema: "19.0-2026.12"
sidebar:
  order: 4
---

**Caminho:** Assinatura Eletrônica → **Documentos para Assinatura**
**Atalho:** `/painel/assinatura-eletronica`
**Quem faz:** quem tem acesso à Assinatura Eletrônica

> A plataforma acompanha sozinha: o provedor avisa quando alguém assina ou
> recusa. Você só entra para cobrar quem falta, cancelar ou pegar o PDF
> assinado.

---

## As situações

| Situação | O que significa |
| --- | --- |
| **Rascunho** | Ainda não foi enviada. Dá para mudar tudo |
| **Enviando** | Está a caminho do provedor. Costuma durar alguns instantes |
| **Em assinatura** | Os assinantes receberam o convite e ainda falta alguém |
| **Concluída** | Todos assinaram e os PDFs assinados estão guardados |
| **Recusada** | Alguém recusou. A solicitação acabou |
| **Expirada** | O prazo venceu, ou o documento foi encerrado no provedor, com assinatura pendente |
| **Cancelada** | Foi cancelada, aqui ou no painel do provedor |
| **Erro** | O envio falhou. A faixa vermelha traz o motivo e diz se é preciso conferir no painel do provedor antes de enviar de novo |

## Passo a passo

1. Assinatura Eletrônica → **Documentos para Assinatura**. A coluna
   **Assinaturas** mostra quantos já assinaram

   ![Lista de solicitações com a coluna Situação](/imagens/assinatura-eletronica/acompanhar-uma-solicitacao-1.png)

2. Use os filtros **Minhas**, **Em assinatura**, **Concluídas** e **Com
   problema** para achar a solicitação. Dá para agrupar por **Situação** ou
   por **Solicitante**
3. Abra a solicitação → aba **Assinantes**. Cada pessoa aparece como
   **Pendente**, **Assinou** ou **Recusou**, com a data em que assinou
4. Falta alguém? Botão **Reenviar Convite**. Só quem ainda não assinou recebe
5. Desistiu? Botão **Cancelar Solicitação** → confirme. Ninguém consegue mais
   assinar
6. Com a solicitação **Concluída**, aba **Documentos** → baixe o arquivo
   assinado de cada documento. Quando o provedor fornece, o **Certificado de
   conclusão** aparece logo abaixo

Se a solicitação nasceu de um documento ou de um contrato, o cartão
**Origem**, no alto, leva de volta a ele.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Alguém assina ou recusa | Atualiza a situação da pessoa e da solicitação. **Conferida em** mostra a última vez em que a plataforma consultou o provedor |
| O último assinante assina | Baixa os PDFs assinados, marca **Concluída** e registra uma nota com os arquivos no histórico do documento ou contrato de origem |
| Alguém recusa ou o prazo vence | Marca **Recusada** ou **Expirada** e avisa no histórico da origem |
| Uma solicitação fica um dia sem notícia | Consulta o provedor por conta própria. Se ela estava presa em **Enviando**, passa para **Erro** |
| Você reenvia o convite | Registra no histórico da solicitação para quem foi |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *O convite acabou de ser reenviado. Aguarde um minuto.* | Espere um minuto entre um reenvio e outro |
| *Todos os assinantes já assinaram.* | Não há a quem reenviar. A solicitação conclui em seguida |
| *Não foi possível reenviar o convite. …* | O provedor recusou: a mensagem traz o motivo. Tente de novo mais tarde |
| Não vejo **Cancelar Solicitação** | Só quem criou a solicitação ou o gestor da Assinatura Eletrônica cancela, e só enquanto ela está em **Rascunho**, **Erro** ou **Em assinatura** |
| *Não foi possível cancelar no provedor. …* | O provedor não respondeu ou recusou. Tente de novo mais tarde |
| *Só é possível excluir solicitações em rascunho ou com erro. As demais foram ao provedor e ficam como registro.* | Use **Cancelar Solicitação** no lugar de excluir |
| A pessoa diz que assinou e ainda aparece **Pendente** | Na DocuSign, a atualização pode levar até 15 minutos. Na ClickSign costuma ser na hora. Confira de novo em seguida |
| A pessoa não recebeu o convite | Confira o e-mail na aba **Assinantes**. Se estava errado, cancele, corrija o contato e crie outra solicitação: o e-mail fica gravado no envio |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Montar e enviar uma solicitação | [Solicitar a assinatura de um documento](/assinatura-eletronica/solicitar-a-assinatura-de-um-documento/) |
| As solicitações de um documento emitido | Abra o documento → cartão **Assinaturas** |
| As assinaturas de um contrato de locação | [Enviar o contrato para assinatura e ativar](/locacao/enviar-para-assinatura-e-ativar/) |
