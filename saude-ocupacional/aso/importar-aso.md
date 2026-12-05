---
description: "Envie o ASO feito pela clínica e deixe a IA preencher o formulário para você conferir."
icon: file-import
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

# Importar o ASO da clínica

**Para que serve:** registrar o ASO feito pela clínica sem digitar tudo: você envia o PDF ou a foto, a IA lê e preenche o formulário, e você confere ao lado do original.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de emitir, importar, concluir e cancelar ASOs.
{% endhint %}

## Antes de começar

* Tenha o ASO em PDF ou foto (JPG, PNG ou WEBP), com até 10 MB.

## Passo a passo

{% stepper %}
{% step %}
### Envie o arquivo

Na Saúde Ocupacional, clique em **Importar ASO**. Arraste o arquivo ou clique em **Escolher arquivo**. Quem lê o documento é a Norma, a IA da GNRx.

<figure><img src="../.gitbook/assets/saude-importar-01.png" alt="Tela Importar ASO com o botão Escolher arquivo em destaque"><figcaption><p>Importar ASO</p></figcaption></figure>
{% endstep %}

{% step %}
### Espere a leitura

Aparece "A IA está lendo o documento. Leva alguns segundos.". A importação também fica em **Importações recentes**.
{% endstep %}

{% step %}
### Confira ao lado do original

O original fica à esquerda e o formulário, já preenchido, à direita. Confira cada campo e a lista **Confira:**, com os avisos (ex.: colaborador não achado pelo CPF ou exame não reconhecido).
{% endstep %}

{% step %}
### Crie o ASO

Clique em **Criar o ASO**. Ele entra em rascunho e segue como os outros: [conclua](emitir-aso.md) e envie o S-2220 pelo módulo eSocial SST.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Nada vira ASO sem a sua conferência. A IA só preenche o formulário.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "CPF não encontrado no ASO: escolha o colaborador." | Escolha o colaborador à mão. |
| "Envie o ASO em PDF ou foto (JPG, PNG, WEBP)." | Envie o arquivo num desses formatos. |
| A leitura falhou | Clique em **Ler de novo** ou em **Descartar** e lance o ASO em **Novo ASO**. |

## Dúvidas comuns

<details>

<summary>O ASO fica guardado na IA?</summary>

Não. O ASO é dado de saúde: vai à IA só para essa leitura, que a empresa pediu, e a sessão não fica gravada.

</details>
