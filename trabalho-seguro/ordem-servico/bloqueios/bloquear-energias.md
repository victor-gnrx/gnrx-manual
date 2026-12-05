---
description: "Bloqueie as energias da máquina, confira a energia zero e libere depois da manutenção (LOTO)."
icon: lock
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

# Bloquear as energias da máquina

**Para que serve:** isolar a máquina das fontes de energia antes da manutenção, com cadeado e etiqueta em cada ponto, conferir a energia zero e liberar no fim (NR-12, item 12.11.3).

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de aplicar, verificar e liberar bloqueios de energia.
{% endhint %}

## Antes de começar

* Cadastre os [pontos de energia da máquina](../maquinas/cadastrar-maquina.md).

## Passo a passo

{% stepper %}
{% step %}
### Aplique o bloqueio

Na máquina ou na ordem, clique em **Bloquear energias**. Informe o **Motivo** e o **Responsável pelo bloqueio**. Em **Cadeados pessoais**, inclua cada trabalhador com o **Nº do cadeado**. Clique em **Aplicar bloqueio**.

<figure><img src="../../.gitbook/assets/os-bloqueio-01.png" alt="Bloqueio de energias com um ponto de energia marcado com 1 e um cadeado pessoal com 2"><figcaption><p>1: cadeado, etiqueta, bloqueio e energia zero de cada ponto. 2: os cadeados pessoais.</p></figcaption></figure>
{% endstep %}

{% step %}
### Marque os pontos

Em cada ponto, informe o cadeado e a etiqueta e marque o bloqueio e a **Energia zero**. Salve.
{% endstep %}

{% step %}
### Verifique a energia zero

Clique em **Verificar energia zero** e escolha quem conferiu no local. Aparece "Energia zero verificada. Pode mexer na máquina.".
{% endstep %}

{% step %}
### Libere no fim

Cada trabalhador clica em **Retirar** no seu cadeado. Confira a área e clique em **Liberar bloqueio**. Com cadeado pessoal ainda no lugar, a liberação pede justificativa.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Onde vejo os bloqueios em vigor?</summary>

Em **Ordens por serviço › Bloqueio de energias**.

</details>

<details>

<summary>Errei o bloqueio.</summary>

Antes de verificar a energia zero, clique em **Cancelar bloqueio** e informe a justificativa.

</details>

<details>

<summary>Tem etiqueta para imprimir?</summary>

Sim. O PDF do bloqueio traz a etiqueta "NÃO OPERE", com a data, o motivo e o responsável.

</details>
