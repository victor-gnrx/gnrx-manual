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

**Para que serve:** dizer, para cada GHE, quais exames entram em cada tipo de ASO: admissional, periódico (a cada N meses), retorno, mudança de risco e demissional.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar exames, médicos, a matriz de exames por GHE e a configuração da saúde ocupacional.
{% endhint %}

## Antes de começar

* [Cadastre os exames](cadastrar-exames-e-medicos.md) e os [GHEs](../estruturas/ghes/criar-ghe.md).

## Passo a passo

{% stepper %}
{% step %}
### Escolha o GHE

Na Saúde Ocupacional, clique em **Configurações › Matriz de exames**. A lista mostra os GHEs, com os de selo **Sem matriz** primeiro, o número de colaboradores e quantos exames há. Embaixo do título, a tela avisa quantos GHEs estão sem matriz: os colaboradores deles ficam fora dos vencimentos. Clique no GHE.

<figure><img src="../.gitbook/assets/saude-matriz-01.png" alt="Matriz de exames do GHE com Sugerir pela NR-7 marcado com 1, Incluir exame com 2, o Periódico em meses com 3 e Salvar matriz com 4"><figcaption><p>1: sugestão da NR-7. 2: inclua o exame. 3: os meses do periódico. 4: salve.</p></figcaption></figure>
{% endstep %}

{% step %}
### Inclua os exames

Clique em **Incluir exame** para cada exame. Marque as colunas **Admissional**, **Retorno**, **Mudança de risco** e **Demissional**. Em **Periódico (meses)**, informe de 1 a 60. Em branco, o exame não entra no periódico.
{% endstep %}

{% step %}
### Salve

Clique em **Salvar matriz**. A matriz sugere os exames do ASO e calcula os vencimentos. Para voltar à lista, clique em **Todos os GHEs**.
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

<summary>A GNRx sugere os exames?</summary>

Sim. Na matriz do GHE, clique em **Sugerir pela NR-7**. A lista mostra os exames pelos agentes de risco do GHE, com os selos **Obrigatório pela NR-7** ou **A critério do médico** e **Já na matriz**; a fundamentação aparece ao passar o mouse. Marque os exames e clique em **Aplicar**. Na matriz vazia, use **Começar pela sugestão da NR-7**.

</details>

<details>

<summary>Vários GHEs têm os mesmos exames.</summary>

Monte e salve a matriz de um. Clique em **Copiar para outros GHEs…**, marque os GHEs (ou use **Marcar todos** ou **Só os sem matriz**) e clique em **Copiar para ... GHEs**. A matriz dos GHEs que já tinham uma é substituída, e a tela avisa quantos são.

</details>

<details>

<summary>O colaborador está em dois GHEs com periodicidades diferentes.</summary>

Vale a menor periodicidade.

</details>
