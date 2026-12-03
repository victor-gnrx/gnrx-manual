---
description: "Como a APR e a Permissão de Trabalho funcionam juntas quando a empresa tem as duas funcionalidades."
icon: link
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

# Usar a APR e a PT juntas

**Para que serve:** ligar cada Permissão de Trabalho à APR aprovada da tarefa e, se a empresa quiser, só liberar a PT com a APR.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar as regras de bloqueio e validade do Trabalho Seguro. Vale só quando a empresa tem a APR e a Permissão de Trabalho.
{% endhint %}

## Antes de começar

* Tenha as duas funcionalidades do Trabalho Seguro liberadas: APR e Permissão de Trabalho.

## Passo a passo

{% stepper %}
{% step %}
### Exija a APR, se quiser

Na Permissão de Trabalho, clique em **Configurações › Bloqueio e validade**. Ligue **Exigir APR aprovada** e clique em **Salvar alterações**. Daí em diante, a PT só vai para liberação ligada a uma APR aprovada.

<figure><img src="../../.gitbook/assets/ts-integracao-01.png" alt="Bloqueio e validade com Exigir APR aprovada marcado com 1 e Salvar alterações com 2"><figcaption><p>1: exija a APR. 2: salve.</p></figcaption></figure>
{% endstep %}

{% step %}
### Aprove a APR

Na APR, faça a APR da tarefa, colha as assinaturas e clique em **Aprovar APR**.
{% endstep %}

{% step %}
### Emita a PT a partir da APR

Na APR aprovada, clique em **Emitir PT desta APR**. Ou, em **Nova permissão**, escolha a **APR da atividade**. A APR precisa ser da mesma unidade da PT.

<figure><img src="../../.gitbook/assets/ts-integracao-02.png" alt="APR aprovada com o botão Emitir PT desta APR em destaque"><figcaption><p>Emitir PT desta APR</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Não vejo o campo da APR na PT.</summary>

A empresa não tem a APR. Sem ele, a PT funciona sozinha.

</details>

<details>

<summary>A empresa desligou a APR. E a regra de exigir APR?</summary>

Deixa de valer sozinha. A PT volta a ser liberada sem APR.

</details>

<details>

<summary>Os modelos são os mesmos?</summary>

Não. Cada módulo tem os próprios modelos: os de APR ficam em **APR › Modelos de APR**, e os de PT em **Permissões de Trabalho › Modelos de PT**.

</details>
