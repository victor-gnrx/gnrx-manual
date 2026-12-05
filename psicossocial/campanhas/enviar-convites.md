---
description: "Mande o link da pesquisa por e-mail e WhatsApp a quem ainda não respondeu."
icon: envelope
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

# Enviar os convites por e-mail e WhatsApp

**Para que serve:** mandar o link da pesquisa, por e-mail e por WhatsApp, a quem ainda não respondeu e tem contato no cadastro.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar avaliações, campanhas de questionário e levantamentos.
{% endhint %}

## Antes de começar

* [Abra a campanha](abrir-campanha.md).
* Cadastre o e-mail ou o telefone dos colaboradores.
* Para o WhatsApp, a empresa precisa da conta do WhatsApp ativa e do template do convite aprovado pela Meta, com os parâmetros nome e link. Informe o nome dele em [Configurar o Psicossocial](../configuracoes/configurar-psicossocial.md).

## Passo a passo

{% stepper %}
{% step %}
### Envie

Na campanha aberta, clique em **Enviar por e-mail/WhatsApp**. Confira o aviso em **Enviar por e-mail e WhatsApp?** e clique em **Enviar**.

<figure><img src="../.gitbook/assets/psico-convites-01.png" alt="Resultado do envio com os convites por e-mail e WhatsApp e quem ficou sem contato"><figcaption><p>Envio dos convites</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira o resultado

Abre **Convites enviados**, com quantos códigos novos foram gerados e quantos convites saíram por e-mail e por WhatsApp. Embaixo, a lista de quem não tem e-mail nem telefone.
{% endstep %}

{% step %}
### Entregue o código a quem ficou sem contato

Quem não tem e-mail nem telefone continua com o código impresso. Se perdeu, clique em **Gerar código novo** na aba **Pendentes** e imprima.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Quem recebe o convite por e-mail ou WhatsApp ganha um código novo, e o código impresso que essa pessoa tinha deixa de valer.
{% endhint %}

## Deu errado?

{% hint style="warning" %}
**"Só a campanha aberta envia convites."**: abra a campanha antes de enviar.
{% endhint %}

## Dúvidas comuns

<details>

<summary>Aparece "O WhatsApp não saiu: falta a conta da empresa ativa ou o template do convite na Configuração."</summary>

Ative a conta do WhatsApp da empresa e informe o **Nome do template** em [Configurar o Psicossocial](../configuracoes/configurar-psicossocial.md). Enquanto isso, o convite sai só por e-mail.

</details>

<details>

<summary>A empresa não tem conta do WhatsApp. Dá para mandar pelo celular?</summary>

Sim. Na campanha aberta, clique em **Convites pelo WhatsApp do celular** e em **Gerar os links**. Para cada pessoa sem resposta e com telefone, clique em **Abrir no WhatsApp**: a mensagem abre pronta, numa aba nova, e a pessoa fica marcada como **Aberto**. A lista só aparece agora: mande todos antes de clicar em **Já mandei os convites**. Essas pessoas ganham código novo, e o anterior deixa de valer.

</details>

<details>

<summary>Quem já respondeu recebe de novo?</summary>

Não. O convite vai só para quem ainda não respondeu.

</details>
