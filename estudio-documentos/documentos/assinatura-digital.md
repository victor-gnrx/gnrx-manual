---
description: "Assine todo PDF emitido com o certificado ICP-Brasil da empresa ou do responsável técnico."
icon: file-signature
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

# Ligar a assinatura digital ICP-Brasil

**Para que serve:** fazer todo PDF que o GNRx emite para a empresa (PGR, OS, APR, PT e os demais) sair assinado com certificado ICP-Brasil, válido no Adobe Reader e no validador do ITI.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador.
{% endhint %}

## Antes de começar

* Tenha o certificado A1 (e-CNPJ da empresa ou e-CPF do responsável técnico), em arquivo .pfx ou .p12, e a senha. É o mesmo cadastro do eSocial: se já foi enviado lá, ele aparece aqui.
* Para enviar ou trocar o certificado, você precisa da permissão de gerenciar os certificados do eSocial.

## Passo a passo

{% stepper %}
{% step %}
### Abra a assinatura digital

Em **Configurações › Documentos**, vá até **Assinatura digital (ICP-Brasil)**.

<figure><img src="../.gitbook/assets/estudio-assinatura-01.png" alt="Assinatura digital ICP-Brasil com o certificado escolhido marcado com 1 e Certificados com 2"><figcaption><p>1: o certificado que assina os PDFs. 2: envie, troque ou desative o certificado.</p></figcaption></figure>
{% endstep %}

{% step %}
### Escolha o certificado

Escolha o certificado na lista (e-CNPJ ou e-CPF, com a validade). Se ele não estiver lá, abra **Certificados** e envie o arquivo ali mesmo.
{% endstep %}

{% step %}
### Confira um PDF

Baixe um documento. O bloco de assinaturas mostra "Assinado digitalmente com certificado ICP-Brasil", o titular e a validade. Abra no Adobe Reader ou no validador do ITI para conferir.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Se o certificado vencer, o PDF não sai** até você trocar. É de propósito: melhor do que entregar sem a assinatura que a empresa espera. Envie o certificado novo em **Certificados** e escolha-o na lista.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "O certificado escolhido para assinar os documentos venceu em .... Envie o novo certificado e escolha-o em Documentos > Assinatura digital." | Envie o certificado novo em **Certificados** e escolha-o na lista. |
| "O certificado escolhido para assinar os documentos foi desativado. Escolha outro em Documentos > Assinatura digital ou desligue a assinatura." | Escolha outro certificado ou **Sem assinatura digital**. |
| "Este certificado venceu em ...." | Escolha um certificado na validade. |
| "Certificado não encontrado ou desativado. Envie o certificado na tela de certificados do eSocial." | Envie o certificado em **Certificados**. |
| "Peça a um administrador da empresa" | Você não tem a permissão de certificados do eSocial. Peça a um Administrador. |

## Dúvidas comuns

<details>

<summary>O Word também sai assinado?</summary>

Não. O Word é a cópia editável. O oficial é o PDF, e o rodapé do Word diz isso.

</details>

<details>

<summary>Como desligo?</summary>

Escolha **Sem assinatura digital**. Os PDFs voltam a sair só com o código de autenticidade.

</details>

<details>

<summary>O certificado fica seguro?</summary>

Sim. Ele fica cifrado e só é aberto na hora de assinar.

</details>
