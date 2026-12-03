---
description: "Confira o que vai ser declarado no S-2240 de um colaborador antes de enviar."
icon: magnifying-glass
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

# Conferir a prévia do S-2240

**Para que serve:** ver, antes de enviar, o que vai ser declarado no S-2240 de um colaborador: agentes, medições, EPC, EPI e responsáveis.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de visualizar a situação do S-2240 dos colaboradores.
{% endhint %}

## Antes de começar

* Tenha o colaborador na [lista do S-2240](acompanhar-situacao.md).

## Passo a passo

{% stepper %}
{% step %}
### Abra a prévia

Em **Eventos › Condições ambientais (S-2240)**, clique na linha do colaborador.

<figure><img src="../.gitbook/assets/esst-previa-01.png" alt="Prévia do S-2240 com O que impede o envio marcado com 1 e Transmitir com 2"><figcaption><p>1: o que corrigir antes. 2: transmita quando nada impedir.</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira

Confira **Ambiente e condição** (Condição desde, Estabelecimento com o CNPJ, Setor, Fonte e Atividades), **Agentes nocivos** (cada agente com a avaliação, a medição, o EPC, o EPI com os CAs e os requisitos da NR-6) e **Responsáveis pelos registros ambientais**. Se houver, **O que impede o envio** traz os links para corrigir.
{% endstep %}

{% step %}
### Leia os avisos

Em **Avisos (não impedem o envio)**, veja o que ficou de fora. Ex.: agente sem código da Tabela 24 ou EPI sem CA.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>O colaborador não tem agente nocivo.</summary>

A prévia mostra "Sem agente nocivo: o colaborador vai com a ausência de agente, sem medição nem EPC/EPI." O código é o 09.01.001 e não se mistura com outros.

</details>

<details>

<summary>O EPI não aparece.</summary>

EPI sem CA no cadastro fica de fora e aparece como aviso. Cadastre o CA do item.

</details>

<details>

<summary>De onde vem a data de início?</summary>

É a mais recente entre a admissão, a entrada no GHE, a data de início dos eventos de SST e a vigência do inventário ou do cadastro.

</details>
