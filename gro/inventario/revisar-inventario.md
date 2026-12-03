---
description: "Abra uma revisão do inventário vigente para corrigir ou atualizar."
icon: rotate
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

# Abrir uma revisão do inventário

**Para que serve:** atualizar o inventário de uma unidade: na revisão periódica, quando algo muda ou para corrigir.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar e editar o rascunho do inventário de riscos.
{% endhint %}

## Antes de começar

* A unidade precisa ter uma versão [publicada](publicar-inventario.md).

## Passo a passo

{% stepper %}
{% step %}
### Abra a revisão

Abra o inventário vigente e clique em **Abrir revisão**. Aparece "Revisão v... aberta.".

<figure><img src="../.gitbook/assets/gro-revisao-01.png" alt="Inventário vigente com o botão Abrir revisão em destaque"><figcaption><p>Abrir revisão</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste e publique

O rascunho começa como cópia da versão vigente. Ajuste as linhas, informe o **Motivo da revisão** e [publique](publicar-inventario.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>A versão antiga some?</summary>

Não. Ela fica como substituída, para consulta.

</details>

<details>

<summary>Mudei a matriz. O rascunho usa a nova?</summary>

Só se você pedir. Clique em **Usar a matriz nova**. As linhas fora da matriz nova voltam a ficar pendentes.

</details>

<details>

<summary>O painel mostra "Revisar após acidente".</summary>

A unidade teve acidente ou doença do trabalho depois da publicação do inventário, inclusive pela CAT direta do eSocial SST. A NR-1 (item 1.5.4.4.6) manda rever a avaliação de riscos. No painel, a seção **Revisar após acidente** mostra a unidade, a versão e quantas ocorrências houve depois da publicação. Clique em **Abrir revisão**. O aviso passa a **Revisão em andamento** e some quando a nova versão é publicada.

</details>

<details>

<summary>A OS dos colaboradores muda?</summary>

Com a Ordem de Serviço do Trabalho Seguro, sim. Quando a versão nova é publicada, a OS de cada um fica pendente para reemitir.

</details>
