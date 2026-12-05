---
description: "Crie atividades da empresa que juntam os riscos típicos e as NRs obrigatórias."
icon: layer-group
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

# Criar uma atividade padrão

**Para que serve:** juntar os riscos típicos de uma atividade da empresa e as NRs obrigatórias, para aplicar em um GHE de uma vez.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar a matriz de risco e as regras do GRO / PGR.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Abra as atividades

Clique em **Configurações › Atividades padrão**. A GNRx já traz 20, como trabalho em altura, espaço confinado e soldagem.

<figure><img src="../.gitbook/assets/gro-atividades-padrao-01.png" alt="Atividade da empresa aberta com Riscos marcado com 1, NRs obrigatórias com 2 e Salvar com 3"><figcaption><p>1: os riscos. 2: as NRs. 3: salve.</p></figcaption></figure>
{% endstep %}

{% step %}
### Crie a atividade

Clique em **Nova atividade**. Para partir de uma da GNRx, abra-a e clique em **Criar uma da empresa a partir desta**.
{% endstep %}

{% step %}
### Escolha riscos e NRs

Dê o **Nome**. Em **Escolher riscos**, escolha até 30. Em **Escolher NRs**, as NRs dos treinamentos obrigatórios. Clique em **Criar atividade**. Aparece "Atividade criada.".
{% endstep %}
{% endstepper %}

Para usar, veja [Adicionar atividades padrão a um GHE](../inventario/adicionar-atividades.md).

## Dúvidas comuns

<details>

<summary>A NR aparece em vermelho.</summary>

A empresa não tem o tipo de treinamento dessa NR. Cadastre em **Configurações › Treinamentos**.

</details>

<details>

<summary>Posso editar uma atividade da GNRx?</summary>

Não. Crie uma da empresa a partir dela.

</details>
