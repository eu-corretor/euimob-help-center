---
title: "Enviar o contrato para assinatura e ativar"
description: "Como mandar o contrato para assinatura eletrônica, acompanhar quem já assinou e ativar a locação para começar a faturar."
secao: locacao
telas: [contratos-locacao]
quem: [corretor, gestor]
funcionalidade: locacao
verificado_em: 2026-12-06
versao_sistema: "19.0-2026.12"
---

**Caminho:** Locação → Operação → **Contratos** → abra o contrato
**Atalho:** `/painel/contratos-locacao`
**Quem faz:** corretor envia para assinatura; gestor ou corretor ativa

> A assinatura **não ativa** o contrato. Quando todos assinarem, uma nota entra
> no histórico do contrato e alguém clica em **Ativar**. É a partir daí que
> faturas, régua e repasses passam a existir.
>
> O que vai para assinatura é o **Contrato de locação** gerado pela
> plataforma com os dados do cadastro. Não é preciso subir um PDF.

---

## Passo a passo

1. Abra o contrato em **Rascunho** → botão **Enviar para assinatura**. A
   situação vira **Em assinatura**
2. Quer ajustar cláusulas ou escolher testemunhas?
   [Emita o contrato](/locacao/emitir-o-contrato-e-o-aditivo/) antes de pedir a assinatura
3. Botão **Solicitar Assinatura Eletrônica** → abre a solicitação já ligada ao
   contrato, com o **Contrato de locação** anexado
4. Aba **Documentos** → confira o PDF. É o último contrato emitido. Se ainda
   não havia nenhum, ou se algum dado impresso mudou depois da emissão, a
   plataforma gera um novo no modelo padrão, com as mesmas testemunhas (ou sem
   testemunhas, se a emissão anterior saiu sem). Sem nenhuma emissão anterior,
   o contrato sai com dois espaços de testemunha em branco: para tirá-los ou
   escolher quem assina, emita antes. Cláusulas ajustadas à mão na emissão
   anterior não se repetem: emita de novo se precisar delas
5. Aba **Assinantes** → confira a lista: proprietários, locatário e
   corresponsáveis, cada um com o cônjuge quando casado, o representante legal
   da imobiliária e as testemunhas escolhidas na emissão. Fiadores só entram
   quando a garantia é **Fiador**. Cada um precisa, no cadastro, de e-mail e de
   nome e sobrenome sem números
6. Escolha o **Provedor** (ClickSign ou DocuSign, com a conta da imobiliária) e
   o **Prazo**
7. Aba **Convite** → ajuste **Assunto** e **Mensagem** se quiser
8. Botão **Enviar para Assinatura**
9. Acompanhe pelo cartão **Assinaturas** no alto do contrato. A solicitação
   passa por **Enviando → Em assinatura → Concluída**. Se o envio falhar, ela
   fica em **Erro**: corrija a causa e clique em **Enviar para Assinatura** de
   novo
10. Com a solicitação **Concluída**, volte ao contrato → botão **Ativar**
11. Confira na aba **Faturamento** o campo **Próxima fatura**: é quando a
    primeira cobrança nasce

Contrato assinado em papel: pule os passos 2 a 9. Gere o PDF pelo botão
**Emitir documento**, imprima, colha as assinaturas, anexe o PDF assinado no
histórico e clique em **Ativar**.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você clica em **Solicitar Assinatura Eletrônica** | Anexa o último **Contrato de locação** emitido, ou gera um novo se não há nenhum ou se algum dado impresso mudou depois (contrato, imóvel, proprietários, cadastro das partes, garantia, encargos, dados da imobiliária). Cria a solicitação com quem assina o contrato |
| Todos assinam | Registra uma nota no histórico do contrato com os PDFs assinados. O contrato **continua em assinatura** até você ativar |
| Alguém recusa ou o prazo vence | A solicitação fica **Recusada** ou **Expirada** e o contrato avisa no histórico. A plataforma fica sabendo pelo provedor, na hora ou na conferência diária |
| Você clica em **Ativar** | Marca o imóvel como alugado, agenda a **Próxima fatura** e o **Próximo reajuste** |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *Informe o valor do aluguel antes de ativar o contrato …* | Grupo Valores → preencha **Aluguel** |
| *Informe a garantia do contrato … antes de ativá-lo. Use a modalidade 'Sem garantia' quando não houver* | Aba Garantias → adicione uma linha, nem que seja **Sem garantia** |
| *O imóvel … não tem proprietário. Informe os proprietários no cadastro do imóvel antes de ativar o contrato …* | [Cadastre o proprietário](/locacao/cadastrar-proprietario-e-padroes-de-contrato/) e volte |
| *A gestão de aluguel não está contratada para …* | A Locação não está no plano da imobiliária. Fale com o suporte |
| *O contrato … está em 'Cancelado' e não pode ir para 'Ativo'* | Botão **Voltar para rascunho** e refaça o caminho |
| *Preencha antes de emitir (…): …* | Falta um dado que o contrato imprime. Preencha o que a mensagem lista: no contato da parte (CPF, RG, estado civil, endereço), na linha da garantia (**Prestador**, **Número/apólice**, vigência ou **Valor garantido**) ou a **Atividade** do contrato comercial. O **CRECI** é da imobiliária: o gestor preenche em Configurações → Dados do negócio |
| *Cadastre o proprietário do imóvel antes de emitir o documento.* | [Cadastre o proprietário](/locacao/cadastrar-proprietario-e-padroes-de-contrato/) e volte |
| *Informe o fiador do contrato antes de emitir o documento.* | A garantia é **Fiador**. Grupo Partes → preencha **Fiadores** |
| *A caução em dinheiro não pode passar de 3 aluguéis …* | Aba Garantias → reduza o **Valor garantido** da caução |
| *A locação para temporada não pode passar de 90 dias …* | Grupo Vigência → ajuste **Início** e **Prazo (meses)** ou **Fim** |
| Não vejo **Solicitar Assinatura Eletrônica** | Você não tem acesso à Assinatura Eletrônica, ou o contrato não está em Rascunho nem Em assinatura. Peça o acesso ao gestor |
| A lista de **Provedor** está vazia | Não há conta de assinatura ligada. O gestor liga a [ClickSign](/assinatura-eletronica/conectar-a-clicksign/) ou a [DocuSign](/assinatura-eletronica/conectar-a-docusign/) · `/painel/provedores-assinatura` |
| *O contato … não tem e-mail* · *… precisa de nome e sobrenome para assinar* · *O nome do contato … tem números* | Abra o contato e corrija o e-mail ou o nome antes de enviar |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Ajustar cláusulas, escolher testemunhas ou só gerar o PDF | [Emitir o contrato de locação e o aditivo](/locacao/emitir-o-contrato-e-o-aditivo/) |
| Ver todas as solicitações de assinatura | Assinatura Eletrônica → Documentos para Assinatura · `/painel/assinatura-eletronica` |
| Reenviar o convite a quem não assinou | Abra a solicitação → **Reenviar Convite** |
| A tela da solicitação, passo a passo | [Solicitar a assinatura de um documento](/assinatura-eletronica/solicitar-a-assinatura-de-um-documento/) |
| As situações, cancelar e baixar o assinado | [Acompanhar uma solicitação de assinatura](/assinatura-eletronica/acompanhar-uma-solicitacao/) |
| Ligar a conta da imobiliária no provedor | [Conectar a ClickSign](/assinatura-eletronica/conectar-a-clicksign/) ou [Conectar a DocuSign](/assinatura-eletronica/conectar-a-docusign/) |
| Desistir do contrato antes de ativar | Botão **Cancelar** (só em Rascunho ou Em assinatura). **Voltar para rascunho** desfaz o cancelamento |
| Mudar o contrato depois de ativo | [Renovação de contrato](/locacao/renovacao-de-contrato/) ou [Rescisão](/locacao/rescisao-e-termo-de-quitacao/) |
| A primeira fatura | [Faturas mensais](/locacao/faturas-mensais/) |
