---
description: "Defina o que barra a equipe da PT e a validade padrão das permissões."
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

# Ajustar o bloqueio e a validade

**Para que serve:** dizer se treinamento vencido ou documento irregular barra a pessoa na equipe, se a PT exige APR e qual a validade padrão.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar as regras de bloqueio e validade do Trabalho Seguro.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Abra a tela

Clique em **Configurações › Bloqueio e validade**.

<figure><img src="../../.gitbook/assets/pt-bloqueio-01.png" alt="Tela Bloqueio e validade com os bloqueios da equipe e a validade padrão"><figcaption><p>Bloqueio e validade</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste e salve

Em **Equipe da PT**, ligue **Barrar por treinamento** e **Barrar por documento**. Em **EPI do papel**, escolha **Barrar**, **Avisar** (o padrão) ou **Não conferir**: é o EPI exigido no papel do modelo, que precisa estar entregue, ativo e dentro do prazo de troca. Com a APR liberada, ligue **Exigir APR aprovada**, se quiser. Em **Validade padrão**, informe de 1 a 24 horas. Clique em **Salvar**. Aparece "Configuração salva.".
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>E se o bloqueio estiver desligado?</summary>

A pessoa entra na equipe, e a pendência fica registrada na PT.

</details>

<details>

<summary>Aparece "A Gestão de Treinamentos não está ativa: esta regra não tem efeito."</summary>

O bloqueio por treinamento só funciona com o módulo Treinamentos. O de documento, só com a Gestão de Documentos.

</details>
