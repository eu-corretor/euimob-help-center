---
title: "Integrar outro sistema pela API"
description: "O que a API do Eu Imob faz, como gerar a chave de acesso, como as fotos entram e o que saber antes de ligar o site ou o sistema de um parceiro."
secao: integracoes
telas: []
quem: [gestor]
versao_sistema: "19.0-2026.12"
sidebar:
  order: 2
---

**Caminho:** sua foto no canto superior direito → **Minha conta** → aba **Segurança** → **Add API Key**
**Quem faz:** gestor, ou o usuário criado só para a integração

> Este guia responde às perguntas que o desenvolvedor de outro sistema (um
> site, um CRM, um aplicativo) costuma fazer antes de se ligar ao Eu Imob.
> Leia e repasse a ele. Os detalhes técnicos (endereços, campos, exemplos de
> código) ficam na **Documentação da API**, dentro do sistema.

---

## Antes de começar

A API só fica disponível para quem tem **Imóveis**, **Contatos** e **CRM**, em
qualquer nível. Sem as três, o botão **Add API Key** não aparece.

## O sistema tem API?

Sim. É a **API JSON-2**, a interface padrão da base sobre a qual o Eu Imob é
construído, com um recorte da plataforma: só alguns cadastros e alguns campos
de cada um ficam disponíveis. Os protocolos antigos **XML-RPC** e **JSON-RPC**
não são aceitos.

## Dá para criar e atualizar anúncios pela API?

Sim. A API lê, cria e altera:

- imóveis e fotos de imóvel;
- condomínios e fotos de condomínio;
- contatos e oportunidades;
- etiquetas, características de condomínio e itens de vizinhança.

Publicar um imóvel passa pelas mesmas checagens do botão **Publicar** da tela.
Alguns campos são só de leitura: a situação, a página no site e a data de
publicação do imóvel, e o estágio, o responsável e a equipe da oportunidade.
Esses mudam pela tela ou pelas regras do funil.

**Excluir não é possível pela API.** Exclua pela tela.

## Como funciona o acesso?

Por **chave de API**, não por usuário e senha. A chave pertence a um usuário:
ela vê e altera exatamente o que esse usuário vê e altera, e só na sua
imobiliária.

### Usuário dedicado ou a sua própria chave

| | Usuário só para a integração (recomendado) | Chave na conta do gestor |
| --- | --- | --- |
| No histórico | As alterações aparecem com o nome da integração | As alterações aparecem com o seu nome |
| Para cortar o acesso | Arquive o usuário, ou entre com o login dele e exclua a chave | Exclua a chave, sem trocar a sua senha |
| Documentação da API | O desenvolvedor entra com esse usuário e lê sozinho | Só você abre, e repassa ao desenvolvedor |
| Vaga de usuário | **Ocupa uma vaga do seu plano** | Não ocupa |

Para criar o usuário da integração, vá em **Configurações → Equipe → Novo**
e, no bloco **Funcionalidades**, dê a ele qualquer nível em **Imóveis**,
**Contatos** e **CRM**. Se o plano não tiver vaga livre, use a chave na sua própria conta.

### Gerar a chave

Faça estes passos entrando com o usuário que vai ser dono da chave.

1. Clique na sua foto no canto superior direito → **Minha conta**
2. Abra a aba **Segurança**
3. Em **Chaves de API**, clique em **Add API Key**
4. Digite a sua senha e clique em **Confirmar senha**
5. Em **Nomeie sua chave**, escreva para que ela serve, por exemplo
   "Site da imobiliária". É o único jeito de reconhecer a chave depois
6. Em **Forneça uma duração para a validade da chave**, troque o padrão
   (**1 Day**) pelo prazo que quiser, até **1 Year** (1 ano)
7. Clique em **Gerar chave**
8. Copie a chave que aparece em **Anote a sua chave** e clique em
   **Concluído!**

> **A chave aparece uma vez só.** Não dá para vê-la de novo depois de fechar a
> janela. Entregue-a ao desenvolvedor por um canal seguro, nunca por e-mail
> aberto ou grupo de mensagens. Quem tem a chave age em nome do usuário dono
> dela.

### Quando a chave vence ou vaza

- Ao fim da duração escolhida, a chave é excluída e a integração para.
  Anote a data e gere uma chave nova antes, para o desenvolvedor trocar a tempo.
- Para cortar o acesso na hora, volte em **Minha conta** → **Segurança** e
  exclua a chave na lista de **Chaves de API**.

## As fotos entram pela API?

Sim, de dois jeitos:

| Como a foto vai | O que acontece |
| --- | --- |
| O arquivo da foto, em **base64** | O sistema guarda e otimiza a foto. A marca d'água entra quando o imóvel está com **Inserir Marca d'Água** ligado e a imobiliária tem uma marca configurada; o imóvel criado pela API segue o ajuste **Inserir Marca d'Água por Padrão** |
| Um **link** para a foto em outro endereço | A foto continua no endereço de origem: o sistema não a baixa e ela não recebe marca d'água |

Não há envio de arquivo comum (formulário com anexo).

## Tem ambiente de teste?

Não. Tudo o que a integração faz cai na sua conta, a mesma que você usa
todos os dias.

Dá para testar sem nada aparecer para o público: o imóvel criado pela API
nasce como **Rascunho**, e imóvel em rascunho não aparece no seu site nem é
enviado aos portais. Ele só vai ao ar quando alguém o publica, pela tela ou
pela API. Para testar com segurança:

- não publique os imóveis de teste;
- não mude a situação dos condomínios de teste: um condomínio também nasce
  como **Rascunho**, mas, se a integração o gravar como **Publicado**, ele
  aparece no site;
- marque os imóveis de teste com uma etiqueta, por exemplo "Teste", para
  achá-los depois (condomínio não tem etiqueta: use um nome fácil de
  reconhecer);
- ao terminar, exclua-os pela tela.

Contatos e oportunidades criados pela API entram direto no CRM e aparecem para
a equipe. Combine o teste com ela antes.

## Tem custo para liberar?

Não. A API já vem incluída para quem tem Imóveis, Contatos e CRM no plano: não
há módulo pago nem taxa de liberação. O único ponto de atenção é o usuário
dedicado, que ocupa uma vaga do plano. A programação da integração fica com
quem desenvolve o outro sistema.

## Documentação técnica

Endereços, cadastros, campos, filtros e exemplos prontos de código estão na
**Documentação da API**. Para abrir: sua foto no canto superior direito →
**Minha conta** → aba **Segurança** → **Documentação da API**, ao lado de
**Add API Key**.

Ela só abre para quem está logado no sistema e tem acesso à API. Com o usuário
dedicado, o desenvolvedor entra com ele e lê sozinho. Com a chave na sua conta,
abra você e repasse o conteúdo.

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| O botão **Add API Key** não aparece | O usuário não tem Imóveis, Contatos e CRM. Dê o acesso em **Configurações → Equipe**, no bloco **Funcionalidades** do usuário |
| *A empresa … atingiu o limite de … usuários do plano. Fale com o suporte para contratar assentos adicionais.* | Não há vaga para o usuário da integração. Use a chave na sua conta ou fale com o suporte |
| O outro sistema recebe *A API externa nao esta disponivel para esta conta.* | O usuário dono da chave perdeu o acesso a Imóveis, Contatos ou CRM. Devolva o acesso ou gere a chave com outro usuário |
| A integração parou de um dia para o outro | A chave venceu ou foi excluída. Gere uma nova e entregue ao desenvolvedor |

## Caminhos relacionados

| Para quê | Onde |
| --- | --- |
| Criar o usuário da integração | Configurações → Equipe → **Novo** · `/painel/usuarios` |
| Anunciar nos portais imobiliários | [Enviar imóveis para os portais e receber os leads](/integracoes/portais-imobiliarios/) |
| Ligar o Eu Imob ao Claude ou ao ChatGPT (outra porta, sem chave de API) | [Conectar o Eu Imob ao seu assistente de IA](/ia/conectar-seu-assistente-de-ia/) |
