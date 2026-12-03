---
description: "Monte os riscos de um GHE de uma vez com atividades padrão, como trabalho em altura ou solda."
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

# Adicionar atividades padrão a um GHE

**Para que serve:** montar os riscos de um GHE de uma vez. Cada atividade (trabalho em altura, espaço confinado, soldagem...) traz os riscos típicos, as medidas, os EPIs e os treinamentos pela NR.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar e editar o rascunho do inventário de riscos.
{% endhint %}

## Antes de começar

* [Crie o rascunho](criar-rascunho.md) do inventário da unidade.

## Passo a passo

{% stepper %}
{% step %}
### Clique em Adicionar atividades

No rascunho, clique em **Adicionar atividades** e escolha o GHE.

<figure><img src="../.gitbook/assets/gro-atividades-01.png" alt="Janela Adicionar atividades ao GHE com o GHE marcado com 1, a atividade com 2 e Adicionar ao GHE com 3"><figcaption><p>1: o GHE. 2: marque as atividades. 3: adicione.</p></figcaption></figure>
{% endstep %}

{% step %}
### Marque as atividades

Use **Buscar atividade** e marque uma ou mais. Em **O que entra**, confira os riscos e as medidas. Desmarque o risco que não se aplica ao GHE.
{% endstep %}

{% step %}
### Adicione ao GHE

Clique em **Adicionar ao GHE**. As linhas novas aparecem destacadas, com **Acabou de entrar** e **Pendente de avaliação**.

<figure><img src="../.gitbook/assets/gro-atividades-02.png" alt="Inventário com as linhas novas destacadas, com Acabou de entrar e Pendente de avaliação em destaque"><figcaption><p>Linhas novas</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Depois, [avalie cada linha](avaliar-linha.md).

## Dúvidas comuns

<details>

<summary>Aparece "NR-33: sua empresa ainda não tem esse treinamento".</summary>

A empresa não tem o tipo de treinamento dessa NR. A medida entra como proposta e vira ação do plano. Cadastre o tipo em **Configurações › Treinamentos**.

</details>

<details>

<summary>O risco já estava no GHE.</summary>

Ele fica como estava. A janela mostra "Já está neste GHE: fica como está".

</details>

<details>

<summary>Posso criar atividades da empresa?</summary>

Sim. Veja [Criar uma atividade padrão](../configuracoes/atividades-padrao.md).

</details>
