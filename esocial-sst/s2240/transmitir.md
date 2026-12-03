---
description: "Transmita o S-2240 ao eSocial pela GNRx, com o certificado A1 da empresa."
icon: paper-plane
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: true
---

# Transmitir o S-2240 pela GNRx

**Para que serve:** assinar e enviar o S-2240 ao eSocial direto pela GNRx, com o certificado A1 da empresa, o mesmo da CAT.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de gerar, transmitir e informar o recibo do S-2240.
{% endhint %}

## Antes de começar

* Envie o certificado A1 e ative a transmissão pela GNRx no empregador, em **Configurações › Empregador e certificado**. É a mesma configuração da CAT.
* Corrija os impedimentos da [lista](acompanhar-situacao.md).

## Passo a passo

{% stepper %}
{% step %}
### Escolha quem enviar

Em **Eventos › Condições ambientais (S-2240)**, a tela **Situação do S-2240** abre. Marque os colaboradores e clique em **Transmitir selecionados**, até 50 por vez. A caixa **Só pendentes** deixa na lista só quem falta enviar, e **O que mais impede o envio** mostra o que trava os outros, com o link para corrigir. Ou escolha a **Unidade**, clique em **Transmitir pendentes da unidade** e confirme. Só dá para marcar quem não tem impedimento nem está aguardando o eSocial. Para um só, abra a prévia e clique em **Transmitir**.

<figure><img src="../.gitbook/assets/esst-transmitir-01.png" alt="Situação do S-2240 com colaboradores marcados com 1, Transmitir selecionados com 2 e O que mais impede o envio com 3"><figcaption><p>1: marque quem enviar. 2: transmita. 3: o que impede o envio dos outros, com o link para corrigir.</p></figcaption></figure>
{% endstep %}

{% step %}
### Transmita

A GNRx assina e envia em lotes. O resultado mostra quantos S-2240 foram transmitidos e, em **Ficaram de fora**, quem não foi, com o motivo.
{% endstep %}

{% step %}
### Acompanhe o retorno

O retorno chega sozinho em alguns minutos. O status passa de **Aguardando o eSocial** para **Aceito**, com o recibo, ou **Rejeitado**, com o motivo.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Envie o certificado digital A1 nas Configurações do eSocial." | Envie o certificado. |
| "A transmissão ao eSocial pela GNRx não está ativada para o empregador ...: ative em Configurações do eSocial, ou baixe o XML." | Ative a transmissão ou [baixe o XML](baixar-xml.md). |
| "Sem empregador do eSocial." | Cadastre o empregador em **Configurações › Empregador e certificado**. |
| "Até 50 colaboradores por envio. Desmarque ...." | Desmarque o excesso ou envie pela unidade. |

## Dúvidas comuns

<details>

<summary>Quem fica de fora ao enviar pela unidade?</summary>

Quem está em dia, quem tem S-2240 aguardando o processamento do eSocial e quem tem impedimento. Escolhido um a um, o colaborador em dia é reenviado.

</details>

<details>

<summary>A unidade tem mais de 200 pendentes.</summary>

Cada envio manda até 200. Transmita de novo para mandar o resto.

</details>
