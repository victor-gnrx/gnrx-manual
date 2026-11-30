---
description: "Abra o questionário anônimo e entregue os códigos de acesso aos trabalhadores."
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

# Abrir o questionário

**Para que serve:** abrir o questionário anônimo para os grupos da avaliação e entregar a cada trabalhador o código ou o link de acesso.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar avaliações, campanhas de questionário e levantamentos.
{% endhint %}

## Antes de começar

* [Publique o questionário](../questionarios/cadastrar-questionario.md).
* [Crie a avaliação](../avaliacoes/criar-avaliacao.md).

## Passo a passo

{% stepper %}
{% step %}
### Crie a campanha

Na avaliação, abra a aba Questionários e crie uma campanha. Escolha o questionário, a data de abertura e a de fechamento (até 90 dias). Ajuste a mensagem de abertura, se quiser.

<figure><img src="../.gitbook/assets/psico-campanha-01.png" alt="Nova campanha com o questionário, o período e a mensagem"><figcaption><p>Nova campanha</p></figcaption></figure>
{% endstep %}

{% step %}
### Abra

Abra a campanha. O GNRx gera um código para cada trabalhador dos grupos.
{% endstep %}

{% step %}
### Entregue os códigos agora

Imprima a lista para distribuir ou copie o link de cada um para mandar.

<figure><img src="../.gitbook/assets/psico-campanha-02.png" alt="Lista de códigos de acesso para imprimir ou copiar o link"><figcaption><p>Códigos de acesso</p></figcaption></figure>
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Os códigos aparecem **uma vez só**, na abertura. O GNRx não guarda o código legível. Imprima ou copie antes de fechar a tela.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Já há uma campanha aberta nesta avaliação." | Encerre a outra antes. |
| "O período da campanha já passou. Ajuste as datas antes de abrir." | Ajuste as datas. |
| "A abertura não pode ser no passado." | Escolha hoje ou uma data futura. |

## Dúvidas comuns

<details>

<summary>Um trabalhador perdeu o código.</summary>

Gere um código novo para ele. O antigo deixa de valer. Veja [Acompanhar a adesão](acompanhar-adesao.md).

</details>

<details>

<summary>Entrou gente nova no grupo.</summary>

Gere os códigos de novo para todo o público: quem entrou depois da abertura também recebe.

</details>
