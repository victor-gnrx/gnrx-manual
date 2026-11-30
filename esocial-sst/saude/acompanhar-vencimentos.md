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

Na saúde ocupacional, abra os vencimentos. Escolha a unidade e, se quiser, a situação.

<figure><img src="../.gitbook/assets/esst-saude-vencimentos-01.png" alt="Lista de vencimentos com os exames vencidos e a vencer"><figcaption><p>Vencimentos</p></figcaption></figure>
{% endstep %}

{% step %}
### Leia a situação

Cada colaborador aparece como vencido, a vencer (dentro da antecedência configurada), sem registro (nunca fez o exame) ou em dia. Ele leva a pior situação entre os exames dele.
{% endstep %}

{% step %}
### Emita o ASO

Para quem está vencido ou a vencer, [emita o ASO periódico](emitir-aso.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Um colaborador aparece no fim, sem situação.</summary>

Ele não tem GHE ou o GHE não tem matriz de exames. Monte a matriz.

</details>

<details>

<summary>O ASO em rascunho conta?</summary>

Não. Só os ASOs concluídos contam para os vencimentos.

</details>
