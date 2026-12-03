---
description: "Abra o questionário anônimo e entregue os códigos de acesso aos trabalhadores."
icon: paper-plane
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

# Abrir o questionário

**Para que serve:** abrir o questionário anônimo para os grupos da avaliação e entregar a cada trabalhador o código ou o link de acesso.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar avaliações, campanhas de questionário e levantamentos.
{% endhint %}

## Antes de começar

* [Publique o questionário](../questionarios/cadastrar-questionario.md).
* [Crie a avaliação](../avaliacoes/criar-avaliacao.md).

## Passo a passo

{% stepper %}
{% step %}
### Crie a campanha

Na avaliação, abra a aba **Questionários** e clique em **Nova campanha**. Em **Nova campanha de questionário**, escolha o questionário (o **HSE-IT** já vem pronto), **Abre em** e **Fecha em** (até 90 dias depois). Ajuste a **Mensagem de abertura própria**, se quiser. Clique em **Criar campanha**: ela nasce em rascunho.

<figure><img src="../.gitbook/assets/psico-campanha-01.png" alt="Nova campanha de questionário com o Questionário marcado com 1, Abre em e Fecha em com 2 e Criar campanha com 3"><figcaption><p>1: o questionário. 2: o período. 3: crie a campanha.</p></figcaption></figure>
{% endstep %}

{% step %}
### Abra

Na campanha, clique em **Abrir e gerar códigos**. Em **Abrir a campanha?**, escolha o canal, **Código impresso** ou **Link**, e clique em **Abrir campanha**. O GNRx gera um código para cada trabalhador dos grupos. Depois de abrir, o período e a mensagem não mudam mais.
{% endstep %}

{% step %}
### Entregue os códigos agora

Na janela dos códigos gerados, clique em **Imprimir**, **Baixar CSV** ou **Copiar** para distribuir os códigos e os links. Depois, marque **Já guardei os códigos** e clique em **Fechar**. Para quem não usa celular, baixe o **Formulário para impressão** (PDF ou Word): a pessoa responde no papel e depois lança as respostas na página da pesquisa com o próprio código.

<figure><img src="../.gitbook/assets/psico-campanha-02.png" alt="Janela dos códigos gerados com Imprimir, Baixar CSV e Copiar marcados com 1 e Já guardei os códigos com 2"><figcaption><p>1: imprima, baixe ou copie os códigos. 2: confirme só depois de guardar.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Os códigos aparecem **uma vez só**, na abertura. O GNRx não guarda o código legível. Imprima ou copie antes de clicar em **Já guardei os códigos**.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Já há uma campanha aberta nesta avaliação." | Encerre a outra antes. |
| "O período da campanha já passou. Ajuste as datas antes de abrir." | Ajuste as datas. |
| "A abertura não pode ser no passado." | Escolha hoje ou uma data futura. |

## Dúvidas comuns

<details>

<summary>Posso mandar o link por e-mail ou WhatsApp?</summary>

Sim. Veja [Enviar os convites por e-mail e WhatsApp](enviar-convites.md).

</details>

<details>

<summary>A empresa tem cobrança por avaliação.</summary>

Antes de abrir, a tela avisa quantos créditos vão ser reservados (um por convidado novo) e o saldo. O que não for respondido volta ao encerrar. Veja [Ver os créditos de avaliação](../configuracoes/creditos-de-avaliacao.md).

</details>

<details>

<summary>Um trabalhador perdeu o código.</summary>

Clique em **Gerar código novo** para ele. O antigo deixa de valer. Veja [Acompanhar a adesão](acompanhar-adesao.md).

</details>

<details>

<summary>Entrou gente nova no grupo.</summary>

Gere os códigos de novo para todo o público: quem entrou depois da abertura também recebe.

</details>
