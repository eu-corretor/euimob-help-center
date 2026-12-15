---
title: "Pré-visualizar um documento antes de emitir"
description: "Como ver o PDF de um documento antes de emitir, sem gastar número, baixar o rascunho e voltar para ajustar."
secao: documentos
telas: [imoveis, pipeline, contratos-locacao]
quem: [corretor, gestor]
versao_sistema: "19.0-2026.12"
sidebar:
  order: 3
---

**Caminho:** abra o imóvel, a oportunidade ou o contrato de locação →
**Emitir documento** → botão **Pré-visualizar**
**Atalho:** `/painel/imoveis` · `/painel/pipeline` ·
`/painel/contratos-locacao`
**Quem faz:** quem emite o documento

> A prévia mostra o documento como ele vai sair, mas não emite nada: não gasta
> número, não guarda o PDF e não aparece no cartão **Documentos**. No lugar do
> número, o cabeçalho traz *PRÉVIA — SEM VALIDADE*.

---

## Passo a passo

1. Abra a emissão: **Emitir documento** no imóvel, na oportunidade ou no
   contrato. Veja [Emitir um documento](/documentos/emitir-um-documento/)
2. Escolha o **Documento**, o **Modelo**, as cláusulas e as testemunhas
3. Botão **Pré-visualizar**. O PDF abre numa janela própria

   ![Pré-visualização do documento, marcado como prévia sem validade](/imagens/documentos/pre-visualizar-um-documento-1.png)

4. Confira os dados, as cláusulas e as assinaturas
5. Algo a ajustar? Botão **Voltar**. A emissão reabre com tudo o que você
   tinha escolhido
6. Está certo? Botão **Emitir**, ali mesmo na prévia. Quem tem acesso à
   Assinatura Eletrônica também vê **Emitir e assinar**

Para mandar o rascunho a alguém antes de emitir, botão **Baixar PDF**. O
arquivo é a prévia como está na tela, sem número: não é o documento emitido.

## Quando falta algum dado

Um campo vazio no cadastro não impede a prévia: ele sai em branco ou zerado, e
é assim que você vê o que falta. O que impede a prévia é faltar um cadastro
inteiro de que o documento depende, como o proprietário do imóvel ou o imóvel
principal da oportunidade. Aí a plataforma recusa com a mesma mensagem da
emissão.

Ao clicar em **Emitir**, a plataforma abre **Dados que faltam** com o que está
vazio. Dali também dá para pré-visualizar:

1. Preencha os dados na lista
2. Botão **Pré-visualizar**. A prévia sai com o que você digitou
3. Na prévia, **Emitir** grava os dados no cadastro e emite. **Voltar** leva à
   tela inicial da emissão, com os dados digitados guardados: ao clicar em
   **Emitir** ali, a plataforma emite direto se nada mais falta, e só reabre
   **Dados que faltam** se alguma linha ficou em branco
4. Se você cancelar depois da prévia, nada fica salvo no cadastro

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você pré-visualiza | Monta o PDF com os dados e as escolhas daquele momento e descarta tudo em seguida. A numeração dos documentos não anda |
| Você clica em **Voltar** | Reabre a emissão com o documento, o modelo, as cláusulas e as testemunhas como estavam |
| Você emite depois da prévia | Emite com as mesmas escolhas. O documento ganha número e passa a valer |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| A prévia saiu com um campo em branco ou zerado | O dado está vazio no cadastro. Preencha no cadastro, ou clique em **Emitir** e preencha em **Dados que faltam** |
| Uma recusa no lugar da prévia | A prévia confere as mesmas regras da emissão sobre cláusulas, testemunhas, as perguntas próprias do documento (como as garantias aceitas na autorização de locação) e os cadastros de que ele depende (proprietário, imóvel principal, corretor, parcelas). Veja a tabela de [Emitir um documento](/documentos/emitir-um-documento/) |
| A prévia saiu com um dado errado | O dado está errado no cadastro. **Voltar** → **Cancelar** → corrija no cadastro e abra a emissão de novo |
| Mandei a prévia e a pessoa quer assinar | A prévia não tem validade. Emita o documento e envie o PDF emitido |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Emitir e numerar o documento | [Emitir um documento](/documentos/emitir-um-documento/) |
| Mudar o texto das cláusulas | [Editar os modelos e as cláusulas](/documentos/editar-os-modelos-e-as-clausulas/) |
| Colher as assinaturas | [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/) |
