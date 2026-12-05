---
description: "Veja quem está com exame vencido, a vencer, sem registro ou em dia."
icon: calendar-xmark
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

# Acompanhar os vencimentos dos exames

**Para que serve:** ver quem está com exame periódico vencido, a vencer, sem registro ou em dia, do mais urgente para o menos.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de ver os ASOs, os exames e os vencimentos.
{% endhint %}

## Antes de começar

* [Monte a matriz de exames](montar-matriz-exames.md) dos GHEs.

## Passo a passo

{% stepper %}
{% step %}
### Abra os vencimentos

Na Saúde Ocupacional, clique em **Vencimentos**. No topo, os números **Vencido**, **A vencer**, **Sem registro** e **Em dia**: clique num deles para filtrar. A tela já abre na situação mais urgente que tem gente: **Vencido**, depois **Sem registro**, depois **A vencer**.

<figure><img src="../.gitbook/assets/saude-vencimentos-01.png" alt="Vencimentos com os números do topo marcados com 1, a caixa do colaborador com 2 e Gerar ASOs periódicos com 3"><figcaption><p>1: filtre pelo número. 2: marque. 3: gere os ASOs.</p></figcaption></figure>
{% endstep %}

{% step %}
### Veja os exames

Filtre por **Situação**, **Unidade** ou **Nome ou matrícula**. Cada colaborador mostra quando vence e cada exame com o último feito (ou "nunca feito") e o próximo vencimento. Ele leva a pior situação entre os exames dele.
{% endstep %}

{% step %}
### Gere os ASOs periódicos

Marque os colaboradores, ou deixe sem marcar para usar o filtro da tela. Clique em **Gerar ASOs periódicos**. Em **Gerar ASOs periódicos?**, informe a **Data do ASO** e clique em **Gerar**. Até 200 por vez. Sem ninguém na situação, o botão fica desligado: marque colaboradores ou troque o filtro.

O resultado mostra quantos ASOs foram criados em rascunho e, em **Ficaram de fora**, quem não entrou e por quê. Clique em **Abrir os ASOs** para completar o médico e os resultados de cada um, ou em **Gerar os próximos**, se restarem mais. Veja [Emitir um ASO](emitir-aso.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Aparece "Sem GHE" ou "GHE sem matriz de exames".</summary>

Use **Abrir o colaborador** para incluí-lo num GHE, ou **Montar a matriz** para montar a do GHE.

</details>

<details>

<summary>Quem não pode ser marcado?</summary>

Quem está sem GHE ou com o GHE sem matriz de exames. Quem já tem um ASO periódico em rascunho fica de fora da geração.

</details>

<details>

<summary>Como tiro a lista para fora?</summary>

Clique em **Exportar Excel** ou **Exportar PDF**.

</details>

<details>

<summary>O ASO em rascunho conta?</summary>

Não. Só os ASOs concluídos contam para os vencimentos.

</details>
