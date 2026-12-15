---
title: "Emitir o contrato de locação e o aditivo"
description: "Como gerar o PDF do contrato de locação e do termo aditivo com as cláusulas da imobiliária, escolher testemunhas e ajustar os modelos."
secao: locacao
telas: [contratos-locacao, locacao-modelos-documento]
quem: [corretor, gestor]
funcionalidade: locacao
verificado_em: 2026-12-06
versao_sistema: "19.0-2026.12"
---

**Caminho:** Locação → Operação → **Contratos** → abra o contrato → botão
**Emitir documento**
**Atalho:** `/painel/contratos-locacao` · modelos em
`/painel/locacao-modelos-documento`
**Quem faz:** quem tem acesso à Locação; os modelos, em geral o gestor

> A plataforma monta o contrato com o que está no cadastro: partes, imóvel,
> prazo, aluguel, encargos e garantia. O texto das cláusulas vem do **modelo**,
> que a imobiliária pode editar. Corrija o dado no cadastro, não no PDF.

---

## Passo a passo: o contrato

1. Abra o contrato → botão **Emitir documento**
2. **Modelo**: já vem o **Modelo do contrato (PDF)** do contrato. Sem ele, o
   modelo padrão da **Finalidade** (residencial, comercial ou temporada)
3. **Cláusulas**: o gestor pode desmarcar o que não deve sair neste contrato,
   arrastar para mudar a ordem ou adicionar uma cláusula só para ele. As
   obrigatórias não saem. Para os demais, a lista é só para conferir
4. **Testemunhas**: marque **Incluir testemunhas** se o contrato vai ter.
   Depois escolha até duas, contatos da imobiliária. Quem é parte do contrato
   não pode ser testemunha. Com a caixa desmarcada, que é como ela vem, o
   contrato sai sem testemunhas
5. Botão **Pré-visualizar** para
   [conferir antes de numerar](/documentos/pre-visualizar-um-documento/)
6. Botão **Emitir**. Se faltar algum dado, a plataforma lista o que está vazio:
   preencha ali mesmo e clique em **Salvar e emitir**. O que você preencher
   fica salvo no cadastro
7. O contrato sai numerado. O PDF fica guardado no histórico do contrato e no
   cartão **Documentos**, no alto
8. Para colher as assinaturas, siga para
   [Enviar para assinatura e ativar](/locacao/enviar-para-assinatura-e-ativar/)

## Passo a passo: o aditivo

1. Mude o contrato primeiro (prazo, aluguel, partes ou garantia) e salve. O
   termo aditivo descreve o contrato **como ele está agora**
2. Aba **Aditivos** → **Adicionar linha** → nome, **Tipo**, data, data de
   efeito e descrição → salve
3. Na linha do aditivo, botão **Emitir aditivo**. O modelo é o do tipo do
   aditivo (valor, prazo, partes, garantia ou outro)
4. Aditivo de **Alteração de partes**: em **Partes que se retiram**, escolha o
   locatário ou fiador que saiu. Ele aparece no termo e assina
5. **Testemunhas**, **Pré-visualizar** e **Emitir**, como no contrato. Com
   acesso à Assinatura Eletrônica, **Emitir e assinar** já abre a solicitação
   de assinatura do termo. O aditivo emitido não entra no cartão
   **Documentos** do contrato nem no histórico: ele fica na lista de todos
   os documentos emitidos, no atalho `/painel/documentos-emitidos`

## Os modelos

1. **Locação → Cadastros → Modelos de documento**
2. A plataforma traz um modelo padrão de contrato para cada finalidade e um de
   aditivo para cada tipo. Eles não são editáveis
3. Para ter as cláusulas da imobiliária, duplique o modelo e edite a cópia.
   O passo a passo, com as variáveis, está em
   [Editar os modelos e as cláusulas](/documentos/editar-os-modelos-e-as-clausulas/).
   A cópia passa a ser a padrão da imobiliária para aquela finalidade ou tipo
4. Para usar um modelo só em alguns contratos, escolha-o no campo **Modelo do
   contrato (PDF)** do contrato ou do
   [padrão de contrato](/locacao/cadastrar-proprietario-e-padroes-de-contrato/)

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| A garantia é **Fiador** | Qualifica os fiadores, imprime a cláusula de fiança e inclui os fiadores e cônjuges nas assinaturas |
| A garantia é de outra modalidade | Imprime a cláusula daquela modalidade, com prestador, número, valor e vigência. Fiadores não aparecem |
| O contrato tem mais de uma garantia | Vale a de início mais recente; se alguma não tem data, a última cadastrada |
| A finalidade é **Temporada** | Deixa em branco, para preencher à mão, o número de hóspedes e os horários de entrada e saída |
| Uma parte é casada | Qualifica o cônjuge e põe o bloco de assinatura dele |
| Você emite | Numera o documento e guarda o PDF. O contrato emitido também fica no histórico do contrato |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *Preencha no cadastro antes de emitir: …* | Falta um dado que não dá para preencher no assistente, como **Início**, **Aluguel** ou o **CRECI** da imobiliária (Configurações → Dados do negócio). Preencha e emita de novo |
| *Cadastre o proprietário do imóvel antes de emitir o documento.* | [Cadastre o proprietário](/locacao/cadastrar-proprietario-e-padroes-de-contrato/) e volte |
| *Informe o fiador do contrato antes de emitir o documento.* | A garantia é **Fiador**. Grupo Partes → preencha **Fiadores** |
| *A caução em dinheiro não pode passar de 3 aluguéis …* | Aba Garantias → reduza o **Valor garantido** da caução |
| *A locação para temporada não pode passar de 90 dias …* | Grupo Vigência → ajuste **Início** e **Prazo (meses)** ou **Fim** |
| *Quem é parte do documento não pode ser testemunha: …* | Troque a testemunha por alguém que não assina como parte |
| *Escolha no máximo 2 testemunhas.* | Deixe só duas |
| *As testemunhas precisam ser contatos desta imobiliária.* · *As partes que se retiram precisam ser contatos desta imobiliária.* | Escolha um contato cadastrado na própria imobiliária |
| *Quem continua no contrato não se retira: …* | Em **Partes que se retiram** só entra quem já saiu do contrato. Tire a pessoa do contrato primeiro ou remova-a da lista |
| A cláusula de garantia não é a que eu esperava | Aba Garantias → confira qual linha vale (a de início mais recente, ou a última cadastrada) e apague a que não existe mais |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Colher as assinaturas do contrato | [Enviar para assinatura e ativar](/locacao/enviar-para-assinatura-e-ativar/) |
| Renovar o contrato com novo prazo e valor | [Renovação de contrato](/locacao/renovacao-de-contrato/) |
| Escolher o modelo que os contratos novos herdam | [Cadastrar proprietário e padrões de contrato](/locacao/cadastrar-proprietario-e-padroes-de-contrato/) |
| Ver os contratos já emitidos | Cartão **Documentos** no alto do contrato. Os aditivos não aparecem ali: use `/painel/documentos-emitidos` |
| Ver o documento antes de numerar | [Pré-visualizar um documento antes de emitir](/documentos/pre-visualizar-um-documento/) |
| Enviar para assinatura um documento emitido | [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/) |
| Os outros documentos: autorizações, proposta, recibos | [Emitir um documento](/documentos/emitir-um-documento/) |
