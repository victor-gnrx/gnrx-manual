---
description: "Abra uma ordem por serviço a partir de um modelo da empresa, com a máquina e a equipe."
icon: clipboard-list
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

# Abrir uma ordem por serviço

**Para que serve:** abrir uma ordem de manutenção, de serviço elétrico ou de inspeção a partir de um modelo da empresa, com a máquina e a equipe.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de criar e conduzir ordens por serviço.
{% endhint %}

## Antes de começar

* Tenha um [modelo de ordem](../modelos/montar-modelo.md) da empresa. Os da biblioteca GNRx precisam ser copiados antes.
* Se o modelo exige máquina, [cadastre a máquina](../maquinas/cadastrar-maquina.md).

## Passo a passo

{% stepper %}
{% step %}
### Clique em Nova ordem

Clique em **Ordens por serviço › Nova ordem**.

<figure><img src="../../.gitbook/assets/os-ordem-nova-01.png" alt="Nova ordem com o Modelo marcado com 1, a Máquina com 2 e Criar ordem com 3"><figcaption><p>1: o modelo. 2: a máquina. 3: crie.</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha

Escolha o modelo, a unidade e o setor. Dê o **Título** (ex.: Troca do rolamento da prensa 3) e a **Descrição**. Se o modelo é com máquina, escolha a máquina. Informe o **Início previsto** e o **Fim previsto**.
{% endstep %}

{% step %}
### Monte a equipe, se quiser

Escolha o **Colaborador** e o **Papel** e clique em **Incluir**. Dá para montar a equipe depois, na ordem.
{% endstep %}

{% step %}
### Crie

Clique em **Criar ordem**. A ordem nasce em rascunho, com o código do modelo (ex.: OM-1). Depois, [conduza a ordem](conduzir-ordem.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Aparece "A empresa ainda não tem modelo de ordem".</summary>

Clique em **Ver modelos** e copie um modelo da biblioteca GNRx ou monte um do zero.

</details>

<details>

<summary>O que é cobrado ao sair do rascunho?</summary>

O cabeçalho obrigatório, o mínimo de cada papel da equipe e a máquina.

</details>
