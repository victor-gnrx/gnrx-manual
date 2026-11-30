---
description: "Diga, para cada GHE, em que ASO cada exame entra e a periodicidade."
icon: table-cells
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

# Montar a matriz de exames por GHE

**Para que serve:** dizer, para cada GHE, quais exames entram em cada tipo de ASO: admissional, periódico (a cada N meses), retorno ao trabalho, mudança de risco e demissional.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar exames, médicos, a matriz de exames por GHE e a configuração da saúde ocupacional.
{% endhint %}

## Antes de começar

* [Cadastre os exames](cadastrar-exames-e-medicos.md) e os [GHEs](../estruturas/ghes/criar-ghe.md).

## Passo a passo

{% stepper %}
{% step %}
### Abra a matriz do GHE

Na saúde ocupacional, abra a matriz de exames e escolha o GHE.

<figure><img src="../.gitbook/assets/esst-saude-matriz-01.png" alt="Matriz de exames de um GHE com os tipos de ASO e a periodicidade"><figcaption><p>Matriz de exames</p></figcaption></figure>
{% endstep %}

{% step %}
### Marque os exames

Inclua cada exame e marque em quais ASOs ele entra. No periódico, informe a cada quantos meses (de 1 a 60).
{% endstep %}

{% step %}
### Salve

Salve. A matriz é usada para sugerir os exames do ASO e para calcular os vencimentos.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Cada exame da matriz precisa entrar em ao menos um tipo de ASO." | Marque pelo menos um tipo de ASO no exame. |
| "A periodicidade vai de 1 a 60 meses." | Corrija a periodicidade. |
| "Exame repetido na matriz." | Tire o exame duplicado. |

## Dúvidas comuns

<details>

<summary>O colaborador está em dois GHEs com periodicidades diferentes.</summary>

Vale a menor periodicidade.

</details>
