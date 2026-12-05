---
description: "Registre o ASO no eSocial SST para enviar o S-2220, quando a empresa não tem a Saúde Ocupacional."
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

# Registrar o ASO no eSocial SST

**Para que serve:** registrar o ASO de um colaborador para enviar o S-2220, quando a empresa tem o eSocial SST e não tem o módulo Saúde Ocupacional.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de emitir, importar, concluir e cancelar ASOs.
{% endhint %}

## Antes de começar

* Cadastre os exames e os médicos no eSocial SST, e o coordenador do PCMSO na configuração do ASO. O coordenador vai no S-2220.

## Passo a passo

{% stepper %}
{% step %}
### Crie o ASO

No eSocial SST, no grupo **ASO, S-2220 e S-2221**, abra **ASOs** e clique em **Novo ASO**. Escolha o colaborador, a data e o tipo. Inclua os exames feitos: sem a matriz de exames, você escolhe cada um.

<figure><img src="../.gitbook/assets/esst-aso-01.png" alt="Lista de ASOs do eSocial SST com Novo ASO marcado com 1 e Importar ASO com 2"><figcaption><p>1: novo ASO. 2: importar o ASO da clínica.</p></figcaption></figure>
{% endstep %}

{% step %}
### Registre o resultado

Informe o médico examinador (nome, CRM e UF), o resultado de cada exame e o resultado do ASO: apto ou inapto. Se quiser, clique em **Importar ASO**: a IA lê o arquivo da clínica e você confere ao lado do original.
{% endstep %}

{% step %}
### Conclua e envie

Conclua o ASO e [envie o S-2220](enviar-s2220.md).
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>E os vencimentos e a matriz de exames?</summary>

Ficam no módulo Saúde Ocupacional, com o painel e os periódicos em lote. Com os dois módulos, o ASO é o mesmo registro, e o eSocial SST leva para a Saúde.

</details>
