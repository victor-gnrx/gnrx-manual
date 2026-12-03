---
description: "Envie o S-2220 de cada ASO concluído pela GNRx ou pelo XML para a folha."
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

# Enviar o S-2220

**Para que serve:** enviar ao eSocial o S-2220 (monitoramento da saúde do trabalhador) de cada ASO concluído.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de gerar, transmitir e informar o recibo do S-2220.
{% endhint %}

## Antes de começar

* Conclua o ASO: na Saúde Ocupacional ou, sem ela, [no próprio eSocial SST](registrar-aso.md).
* Para transmitir pela GNRx, configure o empregador e o certificado A1 em **Configurações › Empregador e certificado**.

## Passo a passo

{% stepper %}
{% step %}
### Abra os pendentes

No eSocial SST, clique em **Saúde ocupacional › S-2220**. A lista mostra os ASOs concluídos que nunca foram enviados ou que foram rejeitados, com o que impede o envio.

<figure><img src="../.gitbook/assets/esst-s2220-01.png" alt="S-2220 sem ASO pendente, com o filtro Unidade marcado com 1 e Transmitir selecionados com 2"><figcaption><p>1: a unidade. 2: transmita os marcados.</p></figcaption></figure>
{% endstep %}

{% step %}
### Transmita ou baixe o XML

Marque os ASOs e clique em **Transmitir selecionados** (até 50), ou escolha a **Unidade** e clique em **Transmitir os da unidade**. Para a folha ou a clínica transmitir, baixe o **XML** do ASO.
{% endstep %}

{% step %}
### Acompanhe o retorno

O retorno do eSocial aparece no ASO e no [painel de eventos](../eventos/painel-de-eventos.md). Se a folha transmitiu, clique em **Informar recibo**.
{% endstep %}
{% endstepper %}

## Deu errado?

| Impedimento | O que fazer |
| --- | --- |
| CPF inválido ou sem matrícula | Corrija o cadastro do colaborador. |
| Sem a data de início dos eventos de SST, ou ASO anterior a ela | Informe a data na [configuração do eSocial SST](../configuracoes/configurar-esocial-sst.md). |
| Médico incompleto | Complete o nome, o CRM e a UF do médico no ASO. |
| ASO sem exames | Inclua os exames no ASO. |

## Dúvidas comuns

<details>

<summary>O S-2220 entra no envio automático?</summary>

Sim. Com **Transmitir o S-2240 e o S-2220 sozinhos** ligado, ele vai junto com o S-2240.

</details>

<details>

<summary>O ASO estava errado e já foi enviado.</summary>

Se o eSocial ainda não aceitou, cancele o ASO e refaça.

</details>
