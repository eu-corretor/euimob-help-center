---
title: "Emitir um documento"
description: "Como gerar o PDF de uma autorização, ficha, proposta, recibo ou contrato a partir do imóvel, da oportunidade ou do contrato, com os dados do cadastro."
secao: documentos
telas: [imoveis, pipeline, contratos-locacao, contacts, documentos-emitidos]
quem: [corretor, gestor]
versao_sistema: "19.0-2026.12"
sidebar:
  order: 2
---

**Caminho:** abra o imóvel, a oportunidade ou o contrato de locação →
**Emitir documento**
**Atalho:** `/painel/imoveis` · `/painel/pipeline` ·
`/painel/contratos-locacao`
**Quem faz:** quem tem acesso ao imóvel, à oportunidade ou ao contrato

> A plataforma monta o documento com o que está no cadastro. Corrija o dado no
> cadastro, não no PDF: o próximo documento já sai certo.

---

## Quais documentos existem

| Documento | De onde se emite | Tem cláusulas | Pergunta por testemunhas |
| --- | --- | --- | --- |
| Autorização de venda | Imóvel | Sim | Não: saem dois espaços em branco |
| Ficha de visita | Imóvel | Sim | Não tem |
| Apresentação do imóvel | Imóvel | Não | Não tem |
| Autorização de locação | Imóvel para locação | Sim | Sim |
| Proposta de compra | Oportunidade | Sim | Não: saem dois espaços em branco |
| Recibo de sinal | Oportunidade | Sim | Não: saem dois espaços em branco |
| Contrato de compra e venda | Oportunidade | Sim | Sim |
| Recibo de comissão | Oportunidade ganha | Não | Não tem |
| Ficha cadastral | Contato, botão **Ficha cadastral** | Sim | Não tem |
| Contrato de locação | Contrato de locação | Sim | Sim |
| Aditivo contratual | Contrato de locação, aba **Aditivos** | Sim | Sim |

A Autorização de locação, a Ficha cadastral, o Contrato de locação e o Aditivo
só aparecem para quem contratou a Locação e tem acesso a ela. Para esses dois
últimos, veja
[Emitir o contrato de locação e o aditivo](/locacao/emitir-o-contrato-e-o-aditivo/).

A Apresentação do imóvel é a única que não vai para assinatura.

## Passo a passo

1. Abra o imóvel ou a oportunidade → menu **Ações**, no alto → **Emitir
   documento**. No contrato de locação, o botão **Emitir documento** fica
   direto no alto

   ![Menu Ações aberto no imóvel, com a opção Emitir documento](/imagens/documentos/emitir-um-documento-1.png)
2. **Documento**: escolha qual emitir. A lista só traz os que podem ser
   emitidos dali naquele momento
3. **Modelo**: já vem o modelo padrão da imobiliária. Sem ele, o da
   plataforma. Só aparece nos documentos com cláusulas
4. Alguns documentos fazem perguntas próprias logo abaixo. Veja
   [O que cada documento pergunta](#o-que-cada-documento-pergunta)
5. **Cláusulas**: a lista mostra o que vai sair, na ordem. O gestor pode
   desmarcar o que não deve sair neste documento, arrastar para mudar a ordem
   e adicionar uma cláusula só para ele. As obrigatórias não saem. Para os
   demais, a lista é só para conferir

   ![Tela Emitir documento com o documento, o modelo e a lista de cláusulas](/imagens/documentos/emitir-um-documento-2.png)
6. **Testemunhas**, nos documentos que perguntam: marque **Incluir
   testemunhas** se o documento vai ter. Depois escolha até duas, entre os
   contatos da imobiliária. Se escolher menos de duas, o espaço que sobra sai
   em branco, para assinar no papel. Com a caixa desmarcada, o documento sai
   sem testemunhas
7. Botão **Pré-visualizar** para
   [conferir antes de numerar](/documentos/pre-visualizar-um-documento/)

   ![Pré-visualização do documento, marcado como prévia sem validade](/imagens/documentos/emitir-um-documento-4.png)
8. Botão **Emitir**. A plataforma numera o documento e baixa o PDF
9. Se faltar algum dado, abre a tela **Dados que faltam** com o que está
   vazio. Preencha ali mesmo → **Salvar e emitir**. O que você preencher fica
   salvo no cadastro de cada um

   ![Tela Dados que faltam com os dados do proprietário a preencher](/imagens/documentos/emitir-um-documento-3.png)
10. Para achar o documento depois: cartão **Documentos**, no alto do imóvel,
   da oportunidade, do contato ou do contrato → abra o documento → **Baixar
   PDF**. O aditivo de locação é a exceção: ele não entra no cartão do
   contrato. Ache-o na lista de todos os documentos emitidos da imobiliária,
   pelo atalho `/painel/documentos-emitidos`
11. Para colher as assinaturas, siga para
    [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/)

## O que cada documento pergunta

| Documento | O que você informa na emissão |
| --- | --- |
| Ficha de visita | Grupo **Visita**: **Cliente**, **Data e hora**, **Corretor**, a **Oportunidade** do cliente (o campo aparece depois de escolher o cliente), os imóveis visitados e **Observações** |
| Apresentação do imóvel | Grupo **Apresentação**: **Ocultar endereço** e as fotos que entram |
| Proposta de compra | Grupo **Proposta**: **Validade da proposta** e **Condições especiais** |
| Recibo de comissão | Grupo **Pagamento da comissão**: **Data do pagamento** e **Forma de pagamento**, quando a comissão ainda não consta como paga |
| Autorização de locação | Grupo **Autorização de locação**: **Padrão de contrato de locação**, **Inclui administração** e **Poderes para assinar o contrato de locação**. Em **Garantias aceitas**, as garantias que o proprietário aceita |
| Ficha cadastral | Grupo **Ficha cadastral**: **Papel** de quem preenche e **Imóvel pretendido** |
| Aditivo contratual | Grupo **Aditivo**: **Partes que se retiram**. Preencha quando o aditivo é de alteração de partes |

Os outros documentos não perguntam nada além do modelo, das cláusulas e das
testemunhas.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você emite | Numera o documento, numa sequência por tipo de documento que recomeça a cada ano, e guarda o PDF. O arquivo também fica no histórico do imóvel, da oportunidade, do contato ou do contrato. O aditivo de locação não entra no histórico do contrato |
| Você emite a Ficha de visita com uma **Oportunidade** escolhida | Registra uma visita na oportunidade para cada imóvel da ficha. Imóvel que já tem visita daquela oportunidade no mesmo dia não ganha outra |
| Você baixa o documento de novo | Entrega o mesmo PDF emitido, mesmo que o cadastro ou o modelo tenham mudado depois |
| Uma parte é casada | Qualifica o cônjuge e põe o espaço de assinatura dele |
| Uma cláusula tem situação definida | Só sai quando a situação vale para aquele documento, como a de exclusividade na autorização de venda |
| O gestor mexe nas cláusulas na emissão | Marca o documento como texto ajustado e registra no histórico quem ajustou |
| Você preenche **Dados que faltam** | Grava cada dado no cadastro de quem ele é: no imóvel, na oportunidade ou no contato |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *Preencha no cadastro antes de emitir: …* | Falta um dado que não se preenche na emissão. A mensagem diz de quem: o CPF ou CNPJ de uma das partes, no contato dela, ou os dados pessoais do **corretor responsável**, que ele mesmo completa no próprio perfil. Preencha e emita de novo |
| *Cadastre o proprietário do imóvel antes de emitir a autorização.* | Aba de proprietários do imóvel → inclua o proprietário. Veja [Responsáveis, proprietários e dados internos](/imoveis/responsaveis-proprietarios-e-dados-internos/) |
| *Cadastre quem assina por …: um contato pessoa física ligado à empresa, de preferência com o tipo Responsável legal.* | Uma das partes é empresa e não tem quem assine por ela. Cadastre a pessoa como contato da empresa |
| *Defina o imóvel principal da oportunidade: os vendedores são os proprietários dele.* · *Cadastre os proprietários do imóvel principal: são eles os vendedores.* | Na oportunidade, escolha o imóvel principal. No imóvel, cadastre os proprietários |
| *Defina o corretor da oportunidade: ele assina pela imobiliária.* | Preencha o corretor responsável pela oportunidade |
| *Defina o contato da oportunidade ou a lista de compradores.* · *Os percentuais dos compradores somam …%. Eles precisam somar 100%.* | Acerte o cliente e os compradores na oportunidade |
| Um campo fica destacado em vermelho, com o aviso *Preencha todos os campos obrigatórios da tela antes de seguir, ou descarte as alterações.* | É uma pergunta obrigatória do documento, como **Validade da proposta** na proposta de compra ou **Padrão de contrato de locação** na autorização de locação. Preencha e clique de novo |
| *Cadastre as parcelas do negócio antes de emitir o contrato.* · *O total do pagamento (…) passa do preço (…)* · *O total do pagamento (…) não fecha com o preço (…)* | Contrato de compra e venda → acerte os valores na aba **Fechamento** da oportunidade |
| *O valor recebido nas faturas de honorários (…) é diferente da comissão do negócio (…). Acerte a comissão ou as faturas antes de emitir o recibo.* | Recibo de comissão → confira a comissão da oportunidade e as [faturas de comissão](/financeiro/faturar-a-comissao/) |
| *Marque ao menos uma garantia aceita.* | Autorização de locação → marque uma garantia em **Garantias aceitas**. Se a lista de **Padrão de contrato de locação** está vazia, o gestor [cadastra um](/locacao/cadastrar-proprietario-e-padroes-de-contrato/) |
| *Preencha: …* | Ficou linha em branco em **Dados que faltam**. Preencha todas |
| *Estas cláusulas são obrigatórias e não podem ser retiradas: …* | Uma cláusula obrigatória foi excluída da lista. Escolha o **Modelo** de novo, ou feche e abra a emissão: a lista volta completa |
| *Há dados nesta lista que o documento não pede. Abra a emissão de novo.* | Você trocou o **Documento** depois de a tela **Dados que faltam** ter aberto. Clique em **Cancelar** e abra a emissão de novo, já com o documento certo |
| *Escolha pelo menos uma cláusula.* | O documento não sai sem cláusula. Marque ao menos uma |
| *Cláusula "…": variável inexistente ou indisponível em …* | A cláusula escrita só para este documento usa uma variável que ele não tem. Veja [as variáveis](/documentos/editar-os-modelos-e-as-clausulas/) |
| *Escolha no máximo 2 testemunhas.* | Deixe só duas |
| *As testemunhas precisam ser contatos desta imobiliária.* | Escolha um contato cadastrado na própria imobiliária |
| *Quem é parte do documento não pode ser testemunha: …* | Troque a testemunha por alguém que não assina como parte |
| Não acho o documento na lista | Ele não pode ser emitido dali agora. O Recibo de comissão só sai de oportunidade **ganha**; a Autorização de locação, de imóvel para locação, com a Locação contratada |
| Não consigo mexer nas cláusulas | Só o gestor desmarca, reordena e adiciona. Para mudar o texto de vez, o gestor [edita o modelo](/documentos/editar-os-modelos-e-as-clausulas/) |
| O documento saiu com um dado errado | O dado está errado no cadastro. Corrija lá e emita outro: o documento já emitido não muda |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Ver o documento antes de numerar | [Pré-visualizar um documento antes de emitir](/documentos/pre-visualizar-um-documento/) |
| Colher as assinaturas | [Enviar um documento para assinatura](/documentos/enviar-um-documento-para-assinatura/) |
| Ter as cláusulas da imobiliária | [Editar os modelos e as cláusulas](/documentos/editar-os-modelos-e-as-clausulas/) |
| O contrato de locação e o aditivo | [Emitir o contrato de locação e o aditivo](/locacao/emitir-o-contrato-e-o-aditivo/) |
