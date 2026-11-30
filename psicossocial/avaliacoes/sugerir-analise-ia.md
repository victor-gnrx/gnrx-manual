---
description: "Peça à IA um rascunho da análise técnica, para o responsável técnico revisar e decidir."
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

**Para que serve:** pedir à IA um rascunho da análise técnica, com base só nos dados somados. O responsável técnico revisa, decide e salva.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de registrar a análise técnica dos fatores e integrar ao GRO ou ao GHE (responsável técnico).
{% endhint %}

## Antes de começar

* Tenha pelo menos uma evidência: um [questionário encerrado](../campanhas/acompanhar-adesao.md) ou um [levantamento](registrar-levantamento.md).

## Passo a passo

{% stepper %}
{% step %}
### Peça a sugestão

Na aba **Análise**, peça a sugestão da IA. Leia o aviso que acompanha o rascunho.

<figure><img src="../.gitbook/assets/psico-ia-01.png" alt="Grade da análise com as sugestões da IA e a confiança de cada uma"><figcaption><p>Sugestão da IA</p></figcaption></figure>
{% endstep %}

{% step %}
### Revise cada fator

Cada sugestão preenche a célula com a marca de sugerido pela IA: presente ou não identificado, probabilidade e severidade, a justificativa e a confiança (baixa, média ou alta). Aceite, edite ou descarte.
{% endstep %}

{% step %}
### Grave o que você decidiu

Só o que você gravar vale. Clique em **Gravar análise** em cada fator que aceitar. As ações sugeridas viram atalhos para criar a ação no [plano](plano-de-acao.md).
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
A IA não grava nada sozinha. Quem decide e salva é o responsável técnico.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Ainda não há evidência para a IA analisar: encerre um questionário ou registre um levantamento." | Encerre um questionário ou registre um levantamento. |
| "A IA não respondeu agora. Tente de novo em instantes." | Espere um pouco e peça de novo. |
| "A IA devolveu um rascunho fora do formato. Tente de novo." | Peça de novo. |

## Dúvidas comuns

<details>

<summary>O que a IA lê?</summary>

Só dados somados: as faixas do questionário dos grupos que passaram do corte, a situação de cada fator nos levantamentos e os indicadores da unidade. O texto livre dos levantamentos não vai para a IA, porque pode ter nomes.

</details>

<details>

<summary>A IA vê a resposta de alguém?</summary>

Não. Ela nunca recebe resposta individual.

</details>
