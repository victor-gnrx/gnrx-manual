---
description: "Envie o S-2220 de cada ASO concluído pela GNRx ou pelo XML para a folha."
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

# Enviar o S-2220

**Para que serve:** enviar ao eSocial o S-2220 (monitoramento da saúde do trabalhador) de cada ASO concluído.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de gerar, transmitir e informar o recibo do S-2220.
{% endhint %}

## Antes de começar

* [Conclua o ASO](emitir-aso.md).
* Para transmitir pela GNRx, configure o empregador e o certificado A1 em **Configurações › Empregador e certificado**.

## Passo a passo

{% stepper %}
{% step %}
### Abra os pendentes

No eSocial SST, abra o S-2220. A lista mostra os ASOs concluídos que nunca foram enviados ou que foram rejeitados, com o que impede o envio.

<figure><img src="../.gitbook/assets/esst-s2220-01.png" alt="Lista de ASOs pendentes de S-2220 com os impedimentos"><figcaption><p>S-2220 pendentes</p></figcaption></figure>
{% endstep %}

{% step %}
### Transmita ou baixe o XML

Marque os ASOs (até 50) ou escolha a unidade (até 200 por vez) e transmita pela GNRx. Ou baixe o XML de um ASO para a folha ou a clínica transmitir.
{% endstep %}

{% step %}
### Acompanhe o retorno

O retorno do eSocial aparece no ASO e no [painel de eventos](../eventos/painel-de-eventos.md). Se a folha transmitiu, informe o número do recibo no ASO.
{% endstep %}
{% endstepper %}

## Deu errado?

| Impedimento | O que fazer |
| --- | --- |
| CPF inválido ou sem matrícula | Corrija o cadastro do colaborador. |
| Sem a data de início dos eventos de SST, ou ASO anterior a ela | Informe a data na [configuração do eSocial SST](../configuracoes/configurar-esocial-sst.md). |
| Médico incompleto | Complete o nome, o CRM e a UF do médico no ASO. |
| ASO sem exames | Inclua os exames no ASO. |

## Dúvidas comuns

<details>

<summary>O S-2220 entra no envio automático?</summary>

Sim. Com o envio automático ligado, o S-2220 dos ASOs concluídos vai junto com o S-2240.

</details>

<details>

<summary>O ASO estava errado e já foi enviado.</summary>

Se o eSocial ainda não aceitou, cancele o ASO e refaça. A correção de um S-2220 aceito fica para depois.

</details>
