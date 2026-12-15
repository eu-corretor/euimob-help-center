---
title: "Editar os modelos e as cláusulas"
description: "Como ter as cláusulas da imobiliária nos documentos: duplicar o modelo que vem pronto, editar o texto, usar variáveis e definir quando cada cláusula aparece."
secao: documentos
telas: [imoveis-modelos-documento, locacao-modelos-documento]
quem: [gestor]
versao_sistema: "19.0-2026.12"
sidebar:
  order: 1
---

**Caminho:** Imóveis → Configuração → **Modelos de documento**, ou Locação →
Cadastros → **Modelos de documento**
**Atalho:** `/painel/imoveis-modelos-documento` ·
`/painel/locacao-modelos-documento`
**Quem faz:** gestor

> A plataforma monta o documento com os dados do cadastro. O texto das
> cláusulas vem do **modelo**. Cada documento já tem um modelo pronto, que não
> se altera. Para mudar o texto, você duplica o modelo e edita a cópia, que
> passa a ser da imobiliária.

---

## Onde está cada modelo

| Tela | Modelos |
| --- | --- |
| Imóveis → Configuração → **Modelos de documento** | Autorização de venda, Ficha de visita, Autorização de locação, Proposta de compra, Recibo de sinal, Contrato de compra e venda |
| Locação → Cadastros → **Modelos de documento** | Autorização de locação, Ficha cadastral, Contrato de locação, Aditivo contratual |

A Autorização de locação aparece nas duas telas: é o mesmo modelo. A
Apresentação do imóvel e o Recibo de comissão não têm cláusulas, por isso não
têm modelo.

## Passo a passo: ter o modelo da imobiliária

1. Abra a tela de modelos. A lista vem agrupada por **Tipo**

   ![Lista de modelos de documento agrupada por tipo](/imagens/documentos/editar-os-modelos-e-as-clausulas-1.png)

2. Abra o modelo que vem pronto. No alto aparece o aviso *Este é o modelo
   padrão do sistema e não pode ser alterado*

   ![Modelo que vem pronto, com o aviso e o botão Duplicar para editar](/imagens/documentos/editar-os-modelos-e-as-clausulas-2.png)

3. Botão **Duplicar para editar**. A plataforma abre a cópia, com o nome do
   modelo seguido de *(cópia)*
4. Troque o nome, se quiser
5. Confira o campo **Padrão**. Se a imobiliária ainda não tinha um modelo
   padrão daquele documento, a cópia já nasce marcada: é ela que vem escolhida
   na hora de emitir
6. Edite as cláusulas (abaixo) e salve

Para ter um segundo modelo do mesmo documento, abra o modelo da imobiliária →
botão **Duplicar**. Só um pode ser o **Padrão**; o outro é escolhido no campo
**Modelo**, na hora de emitir.

Nos modelos de Contrato de locação e de Aditivo aparece o campo **Variante**:
a finalidade do contrato (residencial, comercial, temporada) ou o tipo do
aditivo. Ali o **Padrão** é
um por variante.

## Passo a passo: editar as cláusulas

1. No modelo da imobiliária, aba **Cláusulas**
2. Arraste pela alça à esquerda para mudar a ordem. É a ordem em que saem no
   documento
3. Clique numa cláusula para abrir. Edite o **Título** e o texto

   ![Cláusula aberta, com Título, Aparece quando, Obrigatória e Restaurar padrão](/imagens/documentos/editar-os-modelos-e-as-clausulas-3.png)

4. **Aparece quando**: escolha a situação em que a cláusula deve sair, como
   *Autorização com exclusividade*. Sem nada escolhido, ela sai sempre
5. **Obrigatória**: marcada, a cláusula sai sempre e não pode ser retirada na
   hora de emitir
6. **Adicionar uma linha** cria uma cláusula nova. A lixeira no fim da linha
   exclui
7. Salve o modelo

Mudou de ideia sobre uma cláusula que veio do modelo pronto? Abra a cláusula →
**Restaurar padrão** → confirme. O título, o texto e a situação voltam a ser
os do modelo da plataforma.

## Variáveis: os dados do cadastro dentro do texto

Uma variável é um pedaço do texto que a plataforma troca pelo dado do
cadastro na hora de emitir.

1. Escreva o nome da variável entre chaves duplas, no meio do texto:
   `{{ imovel.endereco }}`
2. A lista do que aquele documento aceita está na aba **Variáveis
   disponíveis** do modelo e embaixo do texto de cada cláusula. Copie de lá

   ![Aba Variáveis disponíveis do modelo](/imagens/documentos/editar-os-modelos-e-as-clausulas-4.png)

3. Valores, datas e áreas saem formatados sozinhos. Para outro formato,
   escreva o formato em volta da variável. A lista mostra, ao lado de cada
   variável, os formatos que ela aceita (*também: …*)

| Você escreve | Sai no documento |
| --- | --- |
| `{{ autorizacao.valor_venda }}` | R$ 450.000,00 |
| `{{ moeda_extenso(autorizacao.valor_venda) }}` | quatrocentos e cinquenta mil reais |
| `{{ autorizacao.data_fim }}` | 30/06/2027 |
| `{{ data_extenso(autorizacao.data_fim) }}` | 30 de junho de 2027 |
| `{{ imovel.area_total }}` | 120 m² |

Os exemplos são da Autorização de venda. Cada documento tem a sua lista.

Uma cláusula como *"O imóvel será anunciado por `{{ autorizacao.valor_venda }}`
(`{{ moeda_extenso(autorizacao.valor_venda) }}`)"* sai com o valor do cadastro
do imóvel, em número e por extenso.

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você duplica o modelo que vem pronto | Cria a cópia da imobiliária e, se ainda não havia um padrão daquele documento, marca a cópia como **Padrão** |
| Você salva uma mudança nas cláusulas | Sobe a **Versão** do modelo |
| Alguém emite um documento | Usa o modelo **Padrão** da imobiliária. Sem ele, o da plataforma |
| O modelo muda depois | Os documentos já emitidos continuam com o texto com que foram impressos |
| O documento é impresso | Numera as cláusulas na ordem em que saem. Uma cláusula que não se aplica àquele documento não deixa buraco na numeração. Na Ficha de visita e na Ficha cadastral as cláusulas saem só com o título, sem número |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *Cláusula "…": variável inexistente ou indisponível em …: …* | A variável não existe naquele documento, ou o nome foi digitado errado. Copie da aba **Variáveis disponíveis** |
| *Cláusula "…": há {{ ou }} sem par, ou uma variável com formatação no meio* | Faltou abrir ou fechar as chaves, ou parte da variável está em negrito ou itálico. Apague a variável e digite de novo, inteira e sem formatação |
| *Estas cláusulas são obrigatórias e não podem ser excluídas nem deixar de ser obrigatórias: …* | A cláusula é obrigatória no modelo da plataforma. Você pode mudar o texto, mas não tirá-la |
| *Já existe um modelo padrão de … nesta imobiliária.* | Abra o outro modelo, desmarque **Padrão** e salve. Depois marque neste |
| Não consigo editar o modelo | É o modelo que vem pronto: use **Duplicar para editar** |
| A plataforma recusa quando clico em **Duplicar para editar** ou quando salvo | Só o gestor cria e altera modelos. Peça a ele |
| Não vejo **Restaurar padrão** na cláusula | A cláusula foi criada na imobiliária: não há texto da plataforma para trazer de volta |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Ver só os modelos da imobiliária, ou só os que vêm prontos | Na lista, filtros **Da imobiliária** e **Do sistema** |
| Tirar um modelo de uso sem apagar | Abra o modelo → menu de ações (engrenagem) → **Arquivar**. Ele volta pelo filtro **Arquivados** |
| Um modelo de contrato para cada finalidade e o modelo de um contrato só | [Emitir o contrato de locação e o aditivo](/locacao/emitir-o-contrato-e-o-aditivo/) |
