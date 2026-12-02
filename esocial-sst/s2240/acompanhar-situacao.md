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

No módulo eSocial SST, clique em **Eventos › Condições ambientais (S-2240)**. Escolha a **Unidade** e busque em **Nome ou matrícula**. A caixa **Só pendentes** já vem marcada.

<figure><img src="../.gitbook/assets/esst-situacao-01.png" alt="Situação do S-2240 com O que mais impede o envio marcado com 1 e Só pendentes com 2"><figcaption><p>1: o que impede o envio. 2: só os pendentes.</p></figcaption></figure>
{% endstep %}

{% step %}
### Leia a situação

Cada colaborador aparece como **Em dia**, **Sem S-2240**, **Condições mudaram** ou **Envio rejeitado ou com falha**. Embaixo, o status do envio: Assinado, Aguardando o eSocial, Aceito, Rejeitado ou Falha de comunicação. Em **Lotação**, a fonte diz se os agentes vêm do inventário de riscos do GRO ou do cadastro do GHE.
{% endstep %}

{% step %}
### Corrija o que falta

O impedimento que se repete aparece uma vez só, no topo, em **O que mais impede o envio:**, com quantos colaboradores ele pega em todas as páginas do filtro e o link para corrigir. Na linha do colaborador fica "... impedimentos comuns (no topo da lista)". Os outros aparecem em vermelho na linha. Os links levam a **Abrir as unidades** (CNPJ), **Abrir os colaboradores** (CPF, matrícula, setor, GHE), **Abrir a configuração**, **Abrir o inventário** ou **Abrir o GHE** (medição). Nos impedimentos de medição, o link abre direto o inventário ou o GHE certo. Corrija e volte à lista.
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
| "Escolha uma unidade" | O filtro passou de 5.000 colaboradores. Escolha a **Unidade**. |

## Dúvidas comuns

<details>

<summary>O que faz as condições "mudarem"?</summary>

Qualquer mudança nos agentes, nas medições, no EPC ou no EPI (inclusive o CA), no CNPJ do estabelecimento ou no setor depois do último S-2240.

</details>

<details>

<summary>Como tiro a lista para fora?</summary>

Clique em **Exportar Excel** ou **Exportar PDF**.

</details>

<details>

<summary>Onde vejo os envios anteriores?</summary>

Clique na linha do colaborador. Na prévia, a seção **Histórico** mostra cada S-2240, com o recibo, o status e o selo **Vigente** ou **Substituído**.

</details>
