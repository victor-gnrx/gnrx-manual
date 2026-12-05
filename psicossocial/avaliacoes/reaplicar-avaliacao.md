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

Na avaliação concluída, clique em **Reaplicar** e confirme em **Reaplicar a avaliação?**. O GNRx cria uma avaliação nova na mesma unidade, com o mesmo recorte, os grupos que ainda têm colaboradores e o mesmo responsável técnico, e abre a avaliação nova. O título dela termina com "· reaplicação".
{% endstep %}

{% step %}
### Use o mesmo questionário

Na nova avaliação, [abra a campanha](../campanhas/abrir-campanha.md) com o mesmo questionário da anterior. Só assim o resultado é comparável.
{% endstep %}

{% step %}
### Compare

Depois de encerrar a campanha, clique na aba **Comparação**. Em **Questionário**, cada dimensão mostra "antes · depois" por grupo, com seta verde para melhora e vermelha para piora, e "Melhorou na unidade" ou "Piorou na unidade". Em **Análise técnica**, cada fator mostra a situação antes e depois. Para ver a avaliação anterior, clique em **Abrir a anterior**.

<figure><img src="../.gitbook/assets/psico-comparacao-01.png" alt="Aba Comparação com uma célula antes e depois marcada com 1 e Abrir a anterior com 2"><figcaption><p>1: em cada célula, antes, depois e a variação. 2: abra a avaliação anterior.</p></figcaption></figure>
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

Aparece "—": num dos dois lados, o grupo não passou do corte mínimo de respostas.

</details>
