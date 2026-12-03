---
description: "Planeje a manutenção preventiva da máquina: a ordem sai sozinha na data."
icon: calendar-check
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

# Planejar uma preventiva

**Para que serve:** montar o cronograma da manutenção preventiva de cada máquina (NR-12, item 12.11.2.2). A ordem do modelo sai sozinha, em rascunho, na antecedência.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de planejar as preventivas.
{% endhint %}

## Antes de começar

* Tenha a [máquina](../maquinas/cadastrar-maquina.md) e um [modelo de ordem](../modelos/montar-modelo.md) da empresa.

## Passo a passo

{% stepper %}
{% step %}
### Clique em Nova preventiva

Clique em **Ordens por serviço › Preventivas** e em **Nova preventiva**.

<figure><img src="../../.gitbook/assets/os-preventiva-01.png" alt="Janela Nova preventiva com a Máquina e o Modelo marcados com 1, a Periodicidade com 2 e Criar plano com 3"><figcaption><p>1: a máquina e o modelo. 2: a periodicidade. 3: crie o plano.</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha

Escolha a máquina e o **Modelo da ordem**. Dê o **Título**. Em **Periodicidade**, informe **A cada** quanto tempo. Em **Conta a partir**, escolha **Da conclusão** (da última ordem) ou **Calendário fixo**. Informe a **Próxima data** e **Gerar com antecedência (dias)**. Monte a **Equipe padrão**.
{% endstep %}

{% step %}
### Crie

Clique em **Criar plano**. A ordem sai sozinha na antecedência. Ao concluir a ordem, a próxima data é recalculada.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Preciso da ordem agora.</summary>

Clique em **Gerar agora** no plano.

</details>

<details>

<summary>A preventiva aparece como "vencida".</summary>

A data passou sem a ordem concluída. Conclua a ordem aberta ou gere uma.

</details>
