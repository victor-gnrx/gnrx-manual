---
description: "Veja o resultado do questionário por dimensão e por grupo, depois de encerrar a campanha."
icon: traffic-light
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

# Ver o resultado do questionário

**Para que serve:** ver o resultado somado por dimensão e por grupo, com os fatores do Guia do MTE ligados a cada dimensão.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de visualizar o resultado agregado (nunca individual) das campanhas.
{% endhint %}

## Antes de começar

* [Encerre a campanha](acompanhar-adesao.md).

## Passo a passo

{% stepper %}
{% step %}
### Abra o resultado

Na campanha encerrada, abra o resultado.

<figure><img src="../.gitbook/assets/psico-resultado-01.png" alt="Resultado por dimensão com as notas por grupo marcadas com 1, a legenda com 2 e Registrar devolutiva com 3"><figcaption><p>1: a nota de cada dimensão em cada grupo, na cor da situação. 2: a legenda. 3: registre a devolutiva depois de apresentar.</p></figcaption></figure>
{% endstep %}

{% step %}
### Leia o semáforo

Cada dimensão em cada grupo sai com uma nota de 0 a 100, no sentido do questionário (em algumas dimensões o número alto é ruim, em outras é bom), e a cor diz a situação: **Favorável**, **Atenção** ou **Desfavorável**. Só aparecem os grupos que passaram do corte mínimo. Ao lado, os fatores do Guia que a dimensão mede.
{% endstep %}

{% step %}
### Confira a adesão

Veja a adesão de cada grupo. Abaixo de 60%, aparece um alerta. Depois de apresentar o resultado aos trabalhadores, clique em **Registrar devolutiva**. Veja [Registrar a participação](../avaliacoes/registrar-participacao.md).
{% endstep %}
{% endstepper %}

## Deu errado?

{% hint style="warning" %}
**"O resultado aparece quando a campanha é encerrada (assim ninguém deduz uma resposta acompanhando o painel)."**: [encerre a campanha](acompanhar-adesao.md) primeiro.
{% endhint %}

## Dúvidas comuns

<details>

<summary>Um grupo aparece como "dados insuficientes".</summary>

Ele teve menos respostas que o corte mínimo, ou foi escondido para não revelar outro grupo pela conta. Para ele, use o [levantamento qualitativo](../avaliacoes/registrar-levantamento.md).

</details>

<details>

<summary>Posso ver a resposta de uma pessoa?</summary>

Não. Ninguém vê, nem o administrador. Veja [Entender o anonimato](../primeiros-passos/entender-o-anonimato.md).

</details>
