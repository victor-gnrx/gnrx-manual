---
description: "Veja quem está com exame vencido, a vencer, sem registro ou em dia."
icon: calendar-xmark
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

# Acompanhar os vencimentos dos exames

**Para que serve:** ver quem está com exame periódico vencido, a vencer, sem registro ou em dia, do mais urgente para o menos.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de ver os ASOs, os exames e os vencimentos.
{% endhint %}

## Antes de começar

* [Monte a matriz de exames](montar-matriz-exames.md) dos GHEs.

## Passo a passo

{% stepper %}
{% step %}
### Abra os vencimentos

No eSocial SST, clique em **Saúde ocupacional › Vencimentos**. No topo, os números **Vencido**, **A vencer**, **Sem registro** e **Em dia**: clique num deles para filtrar. A tela abre em **Vencido**.

<figure><img src="../.gitbook/assets/esst-saude-vencimentos-01.png" alt="Vencimentos com os números no topo e a lista de colaboradores"><figcaption><p>Vencimentos</p></figcaption></figure>
{% endstep %}

{% step %}
### Veja os exames

Filtre por **Situação**, **Unidade** ou **Nome ou matrícula**. Cada colaborador mostra quando vence e cada exame com o último feito (ou "nunca feito") e o próximo vencimento. Ele leva a pior situação entre os exames dele.
{% endstep %}

{% step %}
### Emita o ASO

Para quem está vencido ou a vencer, [emita o ASO periódico](emitir-aso.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Aparece "Sem GHE" ou "GHE sem matriz de exames".</summary>

Use **Abrir o colaborador** para incluí-lo num GHE, ou **Montar a matriz** para montar a do GHE.

</details>

<details>

<summary>O ASO em rascunho conta?</summary>

Não. Só os ASOs concluídos contam para os vencimentos.

</details>
