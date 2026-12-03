---
description: "Crie a avaliação psicossocial de uma unidade, com o recorte e os grupos."
icon: clipboard-check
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

# Criar uma avaliação

**Para que serve:** começar a avaliação psicossocial de uma unidade, escolhendo como os trabalhadores serão agrupados.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar avaliações, campanhas de questionário e levantamentos.
{% endhint %}

## Antes de começar

* Lote os colaboradores na unidade e nos [GHEs](../estruturas/ghes/criar-ghe.md).

## Passo a passo

{% stepper %}
{% step %}
### Escolha a unidade e o recorte

No módulo Psicossocial, clique em **Nova avaliação**. Escolha a unidade e o recorte: GHE, setor ou cargo. **Use o GHE**: ele bate com o PGR.

<figure><img src="../.gitbook/assets/psico-avaliacao-01.png" alt="Nova avaliação com a Unidade marcada com 1, Avaliar por com 2, os Grupos com 3 e Criar avaliação com 4"><figcaption><p>1: a unidade. 2: o recorte (use o GHE). 3: os grupos que entram. 4: crie a avaliação.</p></figcaption></figure>
{% endstep %}

{% step %}
### Escolha os grupos

Marque os grupos que entram, com o número de pessoas de cada um. Grupo com menos pessoas que o corte mínimo não vai mostrar resultado de questionário: para ele, use o [levantamento qualitativo](registrar-levantamento.md).
{% endstep %}

{% step %}
### Informe o responsável e a preparação

Em **Identificação e responsável técnico**, informe o responsável técnico e o registro. Se ainda não tiver, informe depois, em **Editar**. Em **Preparação**, anote o contexto: afastamentos, acidentes e queixas. O Guia do MTE pede para reunir esses dados.
{% endstep %}

{% step %}
### Salve

Clique em **Criar avaliação**. A avaliação começa em planejamento e passa para andamento sozinha, quando abre o primeiro questionário ou entra o primeiro levantamento.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "A unidade não tem colaboradores ativos ligados a esse recorte. Confira a lotação e os GHEs." | Lote os colaboradores e coloque-os nos GHEs. |
| "O início não pode ser no futuro." | Use a data de hoje ou uma anterior. |

## Dúvidas comuns

<details>

<summary>Posso trocar o recorte depois?</summary>

Não. O recorte e os grupos ficam travados na criação, com o nome e o número de pessoas daquele momento. Para outro recorte, crie outra avaliação.

</details>
