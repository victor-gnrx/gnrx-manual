---
description: "Informe a data de início, as declarações de EPC e EPI e os responsáveis pelos registros ambientais."
icon: gear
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

# Configurar o eSocial SST

**Para que serve:** informar o que vale para todos os S-2240 da empresa: a data de início dos eventos de SST, as declarações de EPC e EPI, os responsáveis pelos registros ambientais e o envio automático.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar a obrigatoriedade, as declarações de EPC/EPI e os responsáveis do eSocial SST.
{% endhint %}

## Antes de começar

* Tenha o nome, o CPF e o número no conselho (CREA, CRM ou outro) de cada responsável pelos registros ambientais.

## Passo a passo

{% stepper %}
{% step %}
### Abra a configuração

No módulo eSocial SST, clique em **Configurações › Configuração**. Enquanto nada foi salvo, aparece "Ainda não configurado: sem a obrigatoriedade e um responsável, nenhum S-2240 sai.".

<figure><img src="../.gitbook/assets/esst-configuracao-01.png" alt="Configuração do eSocial SST com o Início dos eventos de SST marcado com 1, as respostas de EPC e EPI com 2 e Salvar com 3"><figcaption><p>1: a data de início. 2: EPC e EPI. 3: salve.</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe a data de início

Em **Obrigatoriedade**, informe o **Início dos eventos de SST**: a data em que a empresa passou a enviar os eventos de SST ao eSocial, conforme o grupo dela. Nenhum S-2240 começa antes dessa data.
{% endstep %}

{% step %}
### Declare EPC e EPI

Em **EPC e EPI**, responda **Os EPCs são eficazes?**, **Os EPIs são eficazes?** e **A empresa cumpre os requisitos da NR-6?** (medida de proteção, condição de funcionamento, uso ininterrupto, validade, troca periódica e higienização). Cada uma tem **Sim**, **Não** ou **Sem resposta**, e vale para todos.
{% endstep %}

{% step %}
### Cadastre os responsáveis

Em **Responsáveis pelos registros ambientais**, escolha alguém do cadastro em **Incluir responsável**, ou clique em **Cadastrar novo**. O responsável precisa de nome, CPF, órgão de classe (CRM, CREA ou outro), número e UF. Sem responsável, nenhum S-2240 sai.
{% endstep %}

{% step %}
### Ligue o envio automático, se quiser

Em **Envio automático**, ligue **Transmitir o S-2240 e o S-2220 sozinhos**. Uma vez por dia, a partir das 6h, a GNRx transmite o S-2240 de quem está pendente e sem impedimento, até 200 por dia, e o S-2220 dos ASOs concluídos. Ele usa o certificado A1 de **Configurações › Empregador e certificado**. Vem desligado.
{% endstep %}

{% step %}
### Salve

Salve. Aparece "Configuração do eSocial SST salva".
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "A obrigatoriedade dos eventos de SST começou entre 13/10/2021 e hoje: confira a data do grupo da empresa." | Corrija a data. |
| "Responsável repetido (mesmo CPF)." | Tire o responsável duplicado. |
| "CPF inválido do responsável ...." | Corrija o CPF. |
| "UF inválida do órgão de classe de ...." | Corrija a UF do conselho. |

## Dúvidas comuns

<details>

<summary>A CAT também vai no envio automático?</summary>

Não. A CAT e o afastamento são casos concretos: alguém confere antes de enviar.

</details>

<details>

<summary>Onde fica o certificado A1?</summary>

Em **Configurações › Empregador e certificado**. É a mesma tela de empregadores e certificado da CAT.

</details>

<details>

<summary>Preciso declarar EPC e EPI mesmo sem usar?</summary>

O eSocial só pede quando há EPC implementado ou EPI utilizado. Mas, sem a declaração, o colaborador que precisa dela fica com impedimento.

</details>
