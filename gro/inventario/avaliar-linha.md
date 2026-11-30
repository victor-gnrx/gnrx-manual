---
description: "Avalie um risco do inventário na matriz e defina as medidas de prevenção."
icon: scale-balanced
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

# Avaliar uma linha do inventário

**Para que serve:** classificar um risco na matriz (probabilidade × severidade) e definir as medidas de prevenção. Serve também para incluir um risco novo.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar e editar o rascunho do inventário de riscos.
{% endhint %}

## Antes de começar

* [Crie o rascunho](criar-rascunho.md) do inventário.

## Passo a passo

{% stepper %}
{% step %}
### Abra a linha

No rascunho, o cabeçalho de cada GHE mostra quantas linhas estão **a avaliar**. Na linha, abra o menu **⋮** e clique em **Avaliar**. Para um risco novo, clique em **Nova linha** (ou em **Linha**, no GHE). A linha abre numa página própria, com o resumo ao lado.
{% endstep %}

{% step %}
### Descreva o perigo

Em **1. Onde e qual o perigo**, escolha o GHE e o **Agente de risco**. O texto da biblioteca preenche **Perigo ou fonte** e **Possíveis lesões ou agravos**. Ajuste para a sua realidade. Se o GHE não existe, digite o nome e clique em **Criar o GHE "nome"**. No código eSocial, use o atalho **Usar ..., o código de ... na biblioteca**.

<figure><img src="../.gitbook/assets/gro-linha-01.png" alt="Seção Onde e qual o perigo com o agente escolhido e o texto da biblioteca"><figcaption><p>1. Onde e qual o perigo</p></figcaption></figure>
{% endstep %}

{% step %}
### Avalie na matriz

Em **2. Avaliação**, escolha a **Exposição** e o **Tipo de avaliação**. Na quantitativa, informe o valor medido, a unidade, o limite de tolerância e o nível de ação. Clique na célula da matriz.

<figure><img src="../.gitbook/assets/gro-linha-02.png" alt="Matriz de probabilidade por severidade com uma célula marcada"><figcaption><p>2. Avaliação</p></figcaption></figure>
{% endstep %}

{% step %}
### Defina as medidas

Em **3. Medidas de prevenção**, clique nas sugestões do agente para incluir: medidas, EPIs do catálogo e treinamentos pela NR. Elas vêm na ordem da NR-1: eliminação, substituição, coletiva, administrativa e, por último, EPI. Marque cada uma como implantada ou proposta.

<figure><img src="../.gitbook/assets/gro-linha-03.png" alt="Medidas de prevenção com as sugestões do agente em botões"><figcaption><p>3. Medidas de prevenção</p></figcaption></figure>
{% endstep %}

{% step %}
### Salve

No resumo ao lado, clique em **Salvar avaliação**. Aparece "Avaliação salva.". Na linha nova, clique em **Incluir linha**, ou em **Incluir e lançar outra** para seguir.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe a probabilidade e a severidade." | Clique numa célula da matriz. |
| "O nível ... exige pelo menos uma medida." | Inclua pelo menos uma medida de prevenção. |
| "Na avaliação quantitativa, informe o valor medido e a unidade." | Preencha a medição ou mude para qualitativa. |
| "O nível de ação não pode passar do limite de tolerância." | Corrija os dois valores. |
| "Código do eSocial no formato 00.00.000." | Digite só os números do código da Tabela 24. |

## Dúvidas comuns

<details>

<summary>O que acontece com a medida proposta?</summary>

Ao publicar, ela vira uma ação no [plano de ação](../plano-acao/criar-acao.md).

</details>

<details>

<summary>O que é a seção 4?</summary>

É a **4. Ficha do agente no PGR**, recolhida: ações necessárias, fundamentação legal, metodologia e observações. Já vem da biblioteca. Clique nela para abrir.

</details>
