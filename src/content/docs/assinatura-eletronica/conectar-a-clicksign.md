---
title: "Conectar a ClickSign"
description: "Como ligar a conta da imobiliária na ClickSign ao Eu Imob com o token de acesso, testar a conexão e escolher entre teste e produção."
secao: assinatura-eletronica
telas: [provedores-assinatura]
quem: [gestor]
funcionalidade: assinatura_digital
versao_sistema: "19.0-2026.12"
sidebar:
  order: 1
---

**Caminho:** Assinatura Eletrônica → Configuração → **Provedores** → **Novo**
**Atalho:** `/painel/provedores-assinatura`
**Quem faz:** gestor da Assinatura Eletrônica

> Os documentos saem da **conta da imobiliária** na ClickSign e são cobrados
> por ela, direto pela ClickSign. O Eu Imob só envia e acompanha.

---

## Antes de começar: o token, na ClickSign

1. Entre no painel da ClickSign com a conta da imobiliária
2. Abra Configurações → API
3. Preencha o e-mail do usuário da API e salve. Sem ele, a ClickSign recusa
   tudo o que o token tentar
4. Gere o Access Token e copie

## Passo a passo

1. Assinatura Eletrônica → Configuração → **Provedores** → **Novo**
2. **Nome**: como a equipe vai reconhecer a conta, por exemplo *ClickSign da
   imobiliária*
3. **Provedor**: ClickSign
4. **Prazo padrão (dias)**: o prazo que já vem sugerido em cada solicitação
   nova, de 1 a 90 dias. Quem envia pode mudar
5. No alto, escolha a situação. O provedor nasce **Desabilitado**, e assim
   nada é testado. Escolha **Produção** para valer, ou **Teste (sandbox)**
   para experimentar
6. **Token de acesso**: cole o token
7. Salve. A plataforma testa o token na hora. Token aceito ou recusado, o
   resultado aparece numa faixa
   verde ou vermelha
8. Confira **Credenciais**: **Válidas** quer dizer que está pronto para enviar

   ![Provedor ClickSign em produção, com a faixa verde e as credenciais válidas](/imagens/assinatura-eletronica/conectar-a-clicksign-1.png)

9. Confira **Aviso automático**: preenchido, a ClickSign avisa a plataforma
   assim que alguém assina

Para repetir o teste depois, botão **Testar Conexão**.

A imobiliária tem um provedor ClickSign só. Para passar de teste para
produção, mude a situação e o token no mesmo cadastro.

## Teste ou produção

| Situação | O que significa |
| --- | --- |
| **Teste (sandbox)** | Os documentos vão para o ambiente de testes da ClickSign. Não têm validade jurídica e não são cobrados. Pede o token do ambiente de testes |
| **Produção** | Vale de verdade e é cobrado pela ClickSign |
| **Desabilitado** | Ninguém envia solicitação nova por esta conta. As que já foram enviadas continuam sendo acompanhadas |

## O que a plataforma faz sozinha

| Quando | O que acontece |
| --- | --- |
| Você salva o token | Testa na ClickSign e registra o aviso automático na conta |
| Alguém assina, recusa ou o prazo vence | Fica sabendo pelo aviso da ClickSign. Uma vez por dia, confere também o que ficou parado |
| O token é recusado num envio | Marca as credenciais como **Inválidas** e abre uma atividade para a gestão |
| Você troca o token ou muda entre teste e produção | Trata como outra conta: ao salvar, desfaz o aviso automático da anterior, testa o token novo e registra outro aviso |

## Se der errado

| O que aparece | O que fazer |
| --- | --- |
| *A ClickSign recusou o token porque a conta ainda não tem o e-mail do usuário da API. No painel da ClickSign, abra Configurações → API, preencha o e-mail e tente de novo.* | Preencha o e-mail na ClickSign → volte → **Testar Conexão** |
| **Credenciais** fica **Inválidas** | O token está errado, foi apagado na ClickSign ou é do outro ambiente (teste × produção). Gere outro e cole de novo |
| **Credenciais** fica **Não verificadas**, sem faixa, e não vejo **Testar Conexão** | O provedor está **Desabilitado**. Escolha **Teste (sandbox)** ou **Produção** no alto e salve |
| **Credenciais** fica **Não verificadas**, com o provedor em teste ou produção | A ClickSign não respondeu. O token não foi recusado: espere um pouco → **Testar Conexão** |
| *Token aceito, mas o aviso automático não foi registrado (…). As assinaturas serão conferidas uma vez por dia.* | Dá para enviar, mas a plataforma demora mais a saber quem assinou. Tente **Testar Conexão** de novo mais tarde |
| *Esta imobiliária já tem este provedor configurado.* | Já existe um provedor ClickSign. Abra o que existe, em vez de criar outro |
| *O prazo padrão deve ficar entre 1 e 90 dias.* | Ajuste o **Prazo padrão (dias)** |
| *Este provedor tem solicitações de assinatura registradas e não pode ser excluído. Use Desabilitar para impedir envios novos.* | Mude a situação para **Desabilitado**, no alto |

## Caminhos relacionados

| Para quê | Caminho |
| --- | --- |
| Usar a DocuSign no lugar, ou junto | [Conectar a DocuSign](/assinatura-eletronica/conectar-a-docusign/). Com as duas contas ligadas, quem envia escolhe o **Provedor** em cada solicitação |
| Enviar o primeiro documento | [Solicitar a assinatura de um documento](/assinatura-eletronica/solicitar-a-assinatura-de-um-documento/) |
| Dar acesso à Assinatura Eletrônica a alguém da equipe | [Convidar um usuário](/conta/convidar-um-usuario/) |
