---
description: "Preencha a ordem, colha as assinaturas da equipe e conclua com a decisão final."
icon: list-check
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

# Conduzir e concluir uma ordem

**Para que serve:** levar a ordem do rascunho à conclusão: cabeçalho, checklist, tabelas, fotos, assinaturas e a decisão final, que bloqueia ou libera a máquina.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de criar e conduzir ordens por serviço. A decisão final pode pedir a permissão de dar a decisão final da ordem, conforme o modelo.
{% endhint %}

## Antes de começar

* [Abra a ordem](abrir-ordem.md).

## Passo a passo

{% stepper %}
{% step %}
### Preencha

Abra a ordem em **Ordens por serviço › Ordens**. Preencha o cabeçalho, os itens, as tabelas e as fotos. A lista **Para concluir** mostra o que falta antes de cada clique.

<figure><img src="../../.gitbook/assets/os-ordem-01.png" alt="Ordem em rascunho com a barra de etapas marcada com 1, a lista Para concluir com 2 e Passar para Em execução com 3"><figcaption><p>1: as etapas. 2: o que falta. 3: avance.</p></figcaption></figure>
{% endstep %}

{% step %}
### Colha as assinaturas

Na equipe, clique em **Assinar** em cada pessoa (escrita ou facial). Com assinatura em sequência, cada papel assina depois dos de cima.
{% endstep %}

{% step %}
### Avance as etapas

Clique em **Abrir a ordem** e depois em **Passar para** a próxima etapa. Se o modelo exige bloqueio de energias, a ordem só executa depois do bloqueio verificado: use **Bloquear energias**. Se exige PT, ela só executa com uma Permissão de Trabalho liberada ligada à ordem.
{% endstep %}

{% step %}
### Conclua com a decisão

Clique em **Concluir com a decisão**. Escolha a decisão (ex.: Liberado, Liberado com restrição, Não liberado). Na restrição, informe a **Restrição** e o **Prazo**. Se a decisão é por papel, escolha **Quem decide**. Clique em **Concluir**.
{% endstep %}
{% endstepper %}

A decisão vale para a máquina na hora: a que bloqueia deixa a máquina bloqueada, a que libera a devolve à operação. A ordem fica congelada, com código de autenticidade.

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Há resposta que impede liberar: só as opções que bloqueiam." | Resolva o item impeditivo ou escolha uma decisão que bloqueia. |
| "Libere o bloqueio para dar uma decisão que libera a máquina." | Libere o [bloqueio de energias](../bloqueios/bloquear-energias.md) antes. |
| "Ninguém da equipe num papel que decide assinou ainda." | Colha a assinatura de quem decide. |
| "Salve as alterações antes." | Salve a ordem e conclua. |

## Dúvidas comuns

<details>

<summary>Dá para baixar a ordem?</summary>

Sim, em PDF ou Word. O PDF sai no formulário do modelo.

</details>

<details>

<summary>Como cancelo?</summary>

Em **Mais ações**, clique em **Cancelar ordem** e informe o motivo. A ordem cancelada não muda a máquina.

</details>
