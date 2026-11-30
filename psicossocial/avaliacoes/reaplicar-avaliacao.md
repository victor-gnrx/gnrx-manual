---
description: "Reaplique uma avaliação concluída e compare o antes e o depois."
icon: rotate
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

# Reaplicar uma avaliação e comparar

**Para que serve:** repetir a avaliação depois das medidas, com o mesmo recorte e os mesmos grupos, e ver o antes e o depois por dimensão e por fator.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar avaliações, campanhas de questionário e levantamentos. A comparação pede a permissão de visualizar o resultado agregado (nunca individual) das campanhas.
{% endhint %}

## Antes de começar

* [Conclua a avaliação](concluir-avaliacao.md) que vai reaplicar.

## Passo a passo

{% stepper %}
{% step %}
### Reaplique

Na avaliação concluída, reaplique. O GNRx cria uma avaliação nova na mesma unidade, com o mesmo recorte, os grupos que ainda têm colaboradores e o mesmo responsável técnico.
{% endstep %}

{% step %}
### Use o mesmo questionário

Na nova avaliação, [abra a campanha](../campanhas/abrir-campanha.md) com o mesmo questionário da anterior. Só assim o resultado é comparável.
{% endstep %}

{% step %}
### Compare

Depois de encerrar a campanha, abra a comparação. Ela mostra o antes e o depois de cada dimensão, por grupo, com setas, e a análise técnica dos fatores lado a lado.

<figure><img src="../.gitbook/assets/psico-comparacao-01.png" alt="Comparação antes e depois por dimensão e por fator"><figcaption><p>Comparação</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Só a avaliação concluída pode ser reaplicada." | [Conclua a avaliação](concluir-avaliacao.md) antes. |
| "As duas avaliações usaram questionários diferentes: o resultado não é comparável." | Use o mesmo questionário na próxima campanha. |
| "Falta campanha encerrada numa das avaliações para comparar o questionário." | Encerre a campanha da avaliação nova. |

## Dúvidas comuns

<details>

<summary>Um grupo aparece sem valor na comparação.</summary>

Num dos dois lados, ele não passou do corte mínimo de respostas.

</details>
