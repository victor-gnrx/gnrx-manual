---
description: "Cadastre as máquinas para ligar as ordens e acompanhar quais estão bloqueadas."
icon: gears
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

# Cadastrar uma máquina

**Para que serve:** cadastrar as máquinas para ligar as ordens de manutenção a elas e acompanhar quais estão bloqueadas.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar máquinas.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Clique em Nova máquina

Clique em **Estruturas › Máquinas** e em **Nova máquina**.

<figure><img src="../../.gitbook/assets/os-maquina-01.png" alt="Janela Nova máquina com a TAG e o Nome marcados com 1, a Unidade com 2 e Cadastrar com 3"><figcaption><p>1: TAG e nome. 2: a unidade. 3: cadastre.</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha

Informe a TAG (única na empresa), o nome, o tipo, o fabricante, o modelo, o **Nº de série**, o ano, a unidade e o setor. Clique em **Cadastrar**.
{% endstep %}

{% step %}
### Cadastre os pontos de energia

Na máquina, em **Pontos de energia**, inclua cada ponto onde a energia é cortada: o tipo, o ponto, o dispositivo de bloqueio e como verificar a energia zero. Clique em **Salvar pontos**. Sem eles, a máquina não pode ser bloqueada.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Como a máquina fica bloqueada?</summary>

Pela decisão de uma ordem que bloqueia. A próxima ordem que liberar a devolve à operação. O histórico guarda cada mudança.

</details>

<details>

<summary>Posso desbloquear sem ordem?</summary>

Só se a configuração permitir (**Desbloqueio da máquina › Também à mão**). Aí aparece **Desbloquear à mão**, com justificativa.

</details>
