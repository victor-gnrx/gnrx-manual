---
description: "Peça à Norma, a IA da GNRx, um rascunho da análise técnica, para o responsável técnico revisar e decidir."
icon: wand-magic-sparkles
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

# Sugerir a análise com IA

**Para que serve:** pedir à Norma, a IA da GNRx, um rascunho da análise técnica, com base só nos dados somados. O responsável técnico revisa, decide e salva.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de registrar a análise técnica dos fatores e integrar ao GRO ou ao GHE (responsável técnico).
{% endhint %}

## Antes de começar

* Informe o responsável técnico na [avaliação](criar-avaliacao.md). Sem ele, o botão não aparece.
* Tenha pelo menos uma evidência: um [questionário encerrado](../campanhas/acompanhar-adesao.md) ou um [levantamento](registrar-levantamento.md).

## Passo a passo

{% stepper %}
{% step %}
### Peça a sugestão

Na aba **Análise**, clique em **Pedir à Norma**. Aparece "A Norma está analisando as evidências. Pode levar até 3 minutos. Não feche a tela.". A espera é normal. No fim, aparece "... sugestões da Norma na grade. Nada foi gravado.". Acima da grade, a seção **Rascunho da Norma** traz o aviso, que aparece sempre, e o resumo.

<figure><img src="../.gitbook/assets/psico-ia-01.png" alt="Grade da análise com as sugestões da Norma e a confiança de cada uma"><figcaption><p>Rascunho da Norma</p></figcaption></figure>
{% endstep %}

{% step %}
### Revise cada fator

As células sugeridas ficam com borda violeta tracejada, com "Norma · presente" ou "Norma · não identificado" e a confiança (baixa, média ou alta). Abra cada uma: o quadro "Sugerido pela Norma" fica no topo, e o formulário já vem preenchido. Ajuste o que precisar ou clique em **Descartar sugestão**. Se a célula já tinha uma análise gravada, use **Usar a sugestão** para trocar.
{% endstep %}

{% step %}
### Grave o que você decidiu

Só o que você gravar vale. Clique em **Gravar análise** em cada fator que aceitar: a marca da Norma some da célula. Em **Ações sugeridas**, clique em **Criar ação** para abrir **Nova ação** já preenchida no [plano](plano-de-acao.md). Para jogar fora o resto, clique em **Descartar rascunho**.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
A Norma não grava nada sozinha. Quem decide e salva é o responsável técnico.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Ainda não há evidência para a IA analisar: encerre um questionário ou registre um levantamento." | Encerre um questionário ou registre um levantamento. |
| "A IA não respondeu agora. Tente de novo em instantes." | Espere um pouco e peça de novo. |
| "A IA devolveu um rascunho fora do formato. Tente de novo." | Peça de novo. |
| "A Norma está indisponível. O servidor não está configurado para a sugestão. A análise segue à mão, célula por célula." | Faça a [análise à mão](analisar-fatores.md). Avise o suporte. |
| "A Norma não sugeriu nenhuma análise." | Faça a [análise à mão](analisar-fatores.md). |

## Dúvidas comuns

<details>

<summary>Tem como sugerir sem a Norma?</summary>

Sim. Clique em **Preencher pela evidência**, ao lado. Veja [Preencher a análise pela evidência](preencher-pela-evidencia.md).

</details>

<details>

<summary>A sugestão está demorando.</summary>

É normal levar até 3 minutos. Não feche a tela enquanto o botão estiver carregando.

</details>

<details>

<summary>O que a Norma lê?</summary>

Só dados somados: as faixas do questionário dos grupos que passaram do corte, a situação de cada fator nos levantamentos e os indicadores da unidade. O texto livre dos levantamentos não vai para a Norma, porque pode ter nomes.

</details>

<details>

<summary>A Norma vê a resposta de alguém?</summary>

Não. Ela nunca recebe resposta individual.

</details>
