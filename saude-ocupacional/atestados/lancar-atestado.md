---
description: "Lance os atestados médicos com o CID e acompanhe os alertas de INSS, retorno e CAT."
icon: notes-medical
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

# Lançar um atestado

**Para que serve:** registrar os atestados médicos dos colaboradores, com o CID, e receber os alertas que pedem ação (INSS, exame de retorno, CAT).

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de lançar e editar atestados. Ver o CID pede a permissão de ver os atestados com o CID (dado sensível).
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Lance o atestado

Clique em **Saúde › Atestados** e em **Lançar atestado**. Escolha o **Colaborador** e o **Tipo**: doença, acidente ou doença do trabalho, acompanhamento de familiar, comparecimento ou outros. Informe o **Início** e os **Dias** (no comparecimento, as **Horas**). Busque o **CID-10** e marque **Relacionado ao trabalho (nexo)**, se for o caso. Informe o **Médico que atestou**, o **CRM** e a **UF**, e anexe o **Atestado digitalizado** (PDF ou foto, até 10 MB).

<figure><img src="../.gitbook/assets/saude-atestado-01.png" alt="Detalhe do atestado com o aviso de nexo com o trabalho em destaque"><figcaption><p>Detalhe do atestado, com o aviso</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira os alertas

Depois de lançar, o detalhe abre sozinho, com os avisos que pedem ação:

* mais de 15 dias: encaminhar ao INSS;
* o mesmo CID somando mais de 15 dias em 60 dias;
* 30 dias ou mais: fazer o exame de retorno (NR-7, item 7.5.9);
* nexo com o trabalho: avaliar a CAT.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
O CID é dado sensível. Ele só aparece para quem tem a permissão de ver os atestados com o CID.
{% endhint %}

## Dúvidas comuns

<details>

<summary>Como acho um atestado?</summary>

Filtre por **Unidade**, **Tipo**, **Nexo com o trabalho**, **Cancelados** e **Início do atestado**, ou busque pelo colaborador, pela matrícula ou pelo CID.

</details>

<details>

<summary>Errei o atestado.</summary>

No detalhe, use **Editar** ou **Cancelar o atestado**. O colaborador não muda, e o atestado cancelado não edita. Para ver o arquivo, clique em **Ver o atestado**.

</details>

<details>

<summary>O atestado entra no relatório analítico?</summary>

Sim. O atestado com nexo com o trabalho conta nas doenças do [relatório analítico](../pcmso/relatorio-analitico.md).

</details>
