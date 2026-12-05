---
description: "Publique a versão do inventário que passa a valer na unidade."
icon: circle-check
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

# Publicar o inventário

**Para que serve:** tornar o rascunho a versão que vale na unidade. A versão publicada não muda mais.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de publicar uma versão do inventário de riscos.
{% endhint %}

## Antes de começar

* [Avalie todas as linhas](avaliar-linha.md) do rascunho.

## Passo a passo

{% stepper %}
{% step %}
### Informe o responsável

No rascunho, no cartão **Identificação**, clique em **Editar**. Abre **Identificação do inventário**. Preencha **Responsável**, **Registro profissional** e, se quiser, **Código do documento** e **Motivo da revisão**. Clique em **Salvar**.
{% endstep %}

{% step %}
### Confira o que falta

Se algo impedir, aparece o quadro **Falta para publicar**, com o que falta.

<figure><img src="../.gitbook/assets/gro-publicar-01.png" alt="Rascunho com o quadro Falta para publicar marcado com 1, Editar com 2 e Publicar com 3"><figcaption><p>1: o que falta. 2: informe o responsável. 3: publique.</p></figcaption></figure>
{% endstep %}

{% step %}
### Publique

Clique em **Publicar**. Aparece **Inventário publicado** com o resumo: ações criadas no plano, riscos, EPIs e treinamentos incluídos nos GHEs e, com a Ordem de Serviço do Trabalho Seguro, as OS emitidas.

<figure><img src="../.gitbook/assets/gro-publicar-02.png" alt="Janela Inventário publicado com o resumo do que foi criado"><figcaption><p>Inventário publicado</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "... linhas pendentes de avaliação: abra e salve cada uma." | Abra cada linha **a avaliar** e salve. |
| "Informe o responsável pelo inventário (NR-1 1.5.7.1)." | No cartão **Identificação**, clique em **Editar**. |
| "... linhas sem medida num nível que exige medida." | Inclua uma medida nessas linhas. |
| "Inclua pelo menos uma linha." | Traga os riscos dos GHEs ou inclua uma linha. |

## Dúvidas comuns

<details>

<summary>O que o GNRx faz ao publicar?</summary>

Cria uma ação para cada medida proposta. Inclui nos GHEs os riscos, os EPIs implantados e os treinamentos. Com a Ordem de Serviço do Trabalho Seguro e a emissão automática ligada, emite a OS de quem ficou pendente. Ele só acrescenta: nunca apaga o que já estava no GHE.

</details>

<details>

<summary>Errei depois de publicar.</summary>

Abra uma [revisão](revisar-inventario.md). A versão publicada não muda.

</details>
