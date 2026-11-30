---
description: "Veja quem está em dia, quem está sem S-2240, de quem as condições mudaram e o que falta corrigir."
icon: list-check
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

# Acompanhar a situação do S-2240

**Para que serve:** ver, colaborador por colaborador, quem está em dia, quem está sem S-2240, de quem as condições mudaram e de quem o envio foi rejeitado, e o que falta corrigir.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de visualizar a situação do S-2240 dos colaboradores.
{% endhint %}

## Antes de começar

* [Configure o eSocial SST](../configuracoes/configurar-esocial-sst.md).

## Passo a passo

{% stepper %}
{% step %}
### Abra a situação

No módulo eSocial SST, abra a lista do S-2240. Escolha a unidade e, se quiser, mostre só os pendentes. Busque pelo nome ou pela matrícula.

<figure><img src="../.gitbook/assets/esst-situacao-01.png" alt="Lista do S-2240 com a situação e as pendências de cada colaborador"><figcaption><p>Situação do S-2240</p></figcaption></figure>
{% endstep %}

{% step %}
### Leia a situação

Cada colaborador aparece como **Em dia**, **Sem S-2240**, **Condições mudaram** ou **Envio rejeitado ou com falha**. A coluna da fonte diz se os agentes vêm do inventário de riscos do GRO ou do cadastro do GHE.
{% endstep %}

{% step %}
### Corrija o que falta

Os impedimentos dizem o que corrigir antes de enviar. Corrija no cadastro indicado e volte à lista.
{% endstep %}
{% endstepper %}

## Deu errado?

| Impedimento | O que fazer |
| --- | --- |
| "Cadastre na configuração o responsável pelos registros ambientais." | Inclua o responsável na [configuração](../configuracoes/configurar-esocial-sst.md). |
| "Colaborador sem GHE: sem ele não há como saber a exposição." | Inclua o colaborador num GHE. |
| "Colaborador sem matrícula: informe a mesma matrícula do eSocial (S-2200)." | Informe a matrícula no cadastro do colaborador. |
| "...: informe a técnica de medição no inventário." | No GRO / PGR, complete a medição da linha. |
| "...: a unidade ... da medição não corresponde a uma unidade do eSocial." | Use a unidade de medida aceita pelo eSocial (ex.: dB(A)). |
| "Declare na configuração a eficácia dos EPIs e os requisitos da NR-06/NR-09." | Faça a declaração na [configuração](../configuracoes/configurar-esocial-sst.md). |
| "Mais de 5000 colaboradores no filtro: escolha uma unidade." | Filtre por unidade. |

## Dúvidas comuns

<details>

<summary>O que faz as condições "mudarem"?</summary>

Qualquer mudança nos agentes, nas medições, no EPC ou no EPI (inclusive o CA), no CNPJ do estabelecimento ou no setor depois do último S-2240.

</details>

<details>

<summary>Onde vejo os envios anteriores?</summary>

No histórico do colaborador, com o recibo e o retorno do eSocial.

</details>
