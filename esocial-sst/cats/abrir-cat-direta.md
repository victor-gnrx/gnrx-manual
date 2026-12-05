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

**Para que serve:** registrar a CAT (S-2210) de um acidente ou de uma doença do trabalho quando a empresa não tem o módulo Gestão de Acidentes.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de preencher a CAT (S-2210) e informar o recibo. A lesão pede também a permissão de ver dados de saúde.
{% endhint %}

## Antes de começar

* Para transmitir pela GNRx, configure o empregador e o certificado A1 em **Configurações › Empregador e certificado**.

## Passo a passo

{% stepper %}
{% step %}
### Abra a Nova CAT

No eSocial SST, clique em **Eventos › Nova CAT**. Embaixo do título aparece o prazo legal da CAT.

<figure><img src="../.gitbook/assets/esst-cat-direta-01.png" alt="Tela Nova CAT com as seções O acidente, Onde e Lesão"><figcaption><p>Nova CAT</p></figcaption></figure>
{% endstep %}

{% step %}
### Descreva o acidente

Em **O acidente**, escolha o **Colaborador acidentado**, a **Data e hora** e o **Tipo**: Acidente sem afastamento, Acidente com afastamento, Acidente fatal, Acidente de trajeto ou Doença relacionada ao trabalho. No trajeto e na doença, marque **Houve afastamento**, se houve. Com afastamento, informe o **Retorno previsto**. Escreva **O que aconteceu**.
{% endstep %}

{% step %}
### Diga onde foi

Em **Onde**, a **Unidade** e o **Setor** já vêm da lotação do colaborador; troque se o acidente foi em outro lugar. Informe o **Local exato**.
{% endstep %}

{% step %}
### Informe a lesão

Em **Lesão**, informe a **Parte atingida**, o **Agente causador**, a **Natureza** e a **Descrição da lesão**. Sem acesso a dados de saúde, aparece "A lesão é dado de saúde: quem tem acesso a ela completa na CAT.".
{% endstep %}

{% step %}
### Abra a CAT

Clique em **Abrir a CAT**. Aparece "CAT aberta em rascunho (OC-...). Complete e envie ao eSocial." e a CAT abre. Daí em diante, é a mesma CAT de sempre. Veja [Preencher e enviar a CAT](preencher-e-enviar-cat.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>A empresa tem a Gestão de Acidentes.</summary>

Então **Nova CAT** mostra "Aqui, a CAT começa pela ocorrência": registre o acidente uma vez, e a CAT sai dele já preenchida, junto com a investigação e o afastamento. Clique em **Registrar a ocorrência**.

<figure><img src="../.gitbook/assets/esst-cat-nova-01.png" alt="Nova CAT com a mensagem de que a CAT começa pela ocorrência e o botão Registrar a ocorrência em destaque"><figcaption><p>Com a Gestão de Acidentes</p></figcaption></figure>

</details>

<details>

<summary>E o afastamento (S-2230)?</summary>

Ele é registrado dentro da CAT. Veja [Registrar o afastamento](registrar-afastamento.md).

</details>

<details>

<summary>A CAT vai no envio automático?</summary>

Não. A CAT e o afastamento são casos concretos: alguém confere antes de enviar.

</details>
