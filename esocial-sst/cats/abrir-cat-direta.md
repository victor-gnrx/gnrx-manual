---
description: "Abra a CAT de um acidente pelo eSocial SST, sem o módulo Gestão de Acidentes."
icon: file-medical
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

# Abrir uma CAT direta

**Para que serve:** registrar a CAT (S-2210) de um acidente ou de uma doença do trabalho quando a empresa não tem o módulo Gestão de Acidentes. Quem tem Acidentes continua abrindo a CAT pela ocorrência.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de preencher a CAT (S-2210) e informar o recibo. Os dados da lesão pedem também a permissão de ver dados de saúde.
{% endhint %}

## Antes de começar

* Configure o empregador e o certificado A1, se for transmitir pela GNRx.

## Passo a passo

{% stepper %}
{% step %}
### Abra a CAT direta

No módulo eSocial SST, abra a CAT direta.

<figure><img src="../.gitbook/assets/esst-cat-direta-01.png" alt="Formulário da CAT direta com o colaborador, o tipo, a data e a lesão"><figcaption><p>CAT direta</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha o acidente

Escolha o colaborador e o tipo: acidente sem afastamento, com afastamento, fatal, de trajeto ou doença relacionada ao trabalho. Informe a data e a hora, a descrição, a unidade, o setor e o local. Diga se houve afastamento e a previsão de retorno.
{% endstep %}

{% step %}
### Informe a lesão

Informe a lesão, a parte do corpo atingida, o lado, o agente causador e a natureza da lesão. Sem a permissão de ver dados de saúde, esses campos ficam para o formulário da CAT.
{% endstep %}

{% step %}
### Salve e complete a CAT

Salve. A GNRx abre a CAT em rascunho. Daí em diante, é a mesma CAT de sempre: complete, valide e transmita ou baixe o XML. Veja [Preencher e enviar a CAT](preencher-e-enviar-cat.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>E o afastamento (S-2230)?</summary>

Ele é registrado sobre a mesma CAT direta, como na Gestão de Acidentes.

</details>

<details>

<summary>A empresa contratou o módulo de Acidentes depois.</summary>

A CAT direta aparece lá como ocorrência, com o colaborador acidentado.

</details>

<details>

<summary>A CAT vai no envio automático?</summary>

Não. A CAT e o afastamento são casos concretos: alguém confere antes de enviar.

</details>
