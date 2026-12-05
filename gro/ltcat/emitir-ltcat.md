---
description: "Emita o LTCAT, baixe o laudo e gere a revisão quando o inventário mudar."
icon: stamp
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

# Emitir o LTCAT

**Para que serve:** emitir o laudo depois de conferir tudo, baixar em PDF ou Word e, quando o inventário mudar, gerar a revisão.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar, concluir e emitir o LTCAT.
{% endhint %}

## Antes de começar

* [Gere o rascunho](gerar-ltcat.md) e confira todas as linhas.

## Passo a passo

{% stepper %}
{% step %}
### Confira as pendências

No rascunho, a seção **Para emitir** lista o que falta: os elementos obrigatórios do laudo (IN 128/2022, art. 276) e os agentes ainda para conferir. Com tudo certo, aparece "Tudo pronto. O laudo pode ser emitido."

<figure><img src="../.gitbook/assets/gro-ltcat-03.png" alt="LTCAT em rascunho com o quadro Para emitir marcado com 1 e Emitir com 2"><figcaption><p>1: o que falta. 2: emita.</p></figcaption></figure>
{% endstep %}

{% step %}
### Emita

Clique em **Emitir**. O botão fica travado enquanto houver pendência. O laudo emitido antes, se houver, passa a **Substituído**. Depois de emitido, tudo fica só para leitura, e **Para emitir** vira **Resumo**.
{% endstep %}

{% step %}
### Baixe o laudo

Clique em **Baixar PDF** ou **Baixar Word**. O PDF sai no tema da empresa e com a [assinatura digital](../documentos/assinatura-digital.md), se ela estiver ligada. O rascunho sai marcado "RASCUNHO" e sem assinatura.
{% endstep %}
{% endstepper %}

## Deu errado?

{% hint style="warning" %}
**"Para emitir, falta: ...."**: complete o que a lista mostra e emita de novo.
{% endhint %}

## Dúvidas comuns

<details>

<summary>O inventário mudou depois do laudo.</summary>

A lista mostra "Inventário mudou (v...): gere a revisão". Abra o laudo e clique em **Gerar revisão**: ela sai do inventário novo, com o mesmo número e a versão seguinte, e copia o cabeçalho.

</details>

<details>

<summary>Posso apagar um laudo emitido?</summary>

Não. O emitido é histórico. Só o rascunho tem **Excluir rascunho**.

</details>
