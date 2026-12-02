---
description: "Emita o ASO do colaborador com os riscos e os exames da matriz, conclua e baixe."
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

# Emitir um ASO

**Para que serve:** emitir o Atestado de Saúde Ocupacional (ASO) de um colaborador, com os riscos do GHE e os exames da matriz, e baixar em PDF ou Word, com o conteúdo da NR-7.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de emitir, importar, concluir e cancelar ASOs.
{% endhint %}

## Antes de começar

* [Monte a matriz de exames](montar-matriz-exames.md) do GHE do colaborador.

## Passo a passo

{% stepper %}
{% step %}
### Escolha o colaborador e o tipo

Na Saúde Ocupacional, clique em **ASOs** e depois em **Novo ASO**. Em **Colaborador e exame**, escolha o **Colaborador**, a **Data do ASO** e o **Tipo**. Aparecem o cargo, o setor, a unidade, os riscos e o coordenador do PCMSO, e os exames da matriz já entram.

<figure><img src="../.gitbook/assets/saude-aso-01.png" alt="Novo ASO com o Colaborador marcado com 1, o Tipo com 2, o Médico com 3 e o botão Exame com 4"><figcaption><p>1: colaborador. 2: tipo. 3: médico. 4: inclua os exames.</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe o médico

Em **Médico examinador**, escolha o **Médico** do cadastro ou **Outro médico (da clínica)**, com **Nome**, **CRM** e **UF**.
{% endstep %}

{% step %}
### Registre os exames

Em **Exames**, confira cada linha: **Exame**, **Data** e **Resultado do exame** (Normal, Alterado, Estável ou Agravamento). Na audiometria, escolha a **Ordem da audiometria**: Referencial ou Sequencial. Nos exames "outros", preencha a **Observação**. Para incluir um exame, clique em **Exame**.
{% endstep %}

{% step %}
### Conclua e baixe

Escolha o **Resultado**: Apto ou Inapto. Clique em **Salvar rascunho** e depois em **Concluir**. Se faltar algo, a lista **Para concluir:** mostra o quê. Concluído, baixe em **PDF** ou **Word** e envie o S-2220 pelo módulo eSocial SST.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe se o trabalhador está apto ou inapto." | Escolha o **Resultado**. |
| "Informe o médico que realizou o exame clínico (nome, CRM e UF)." | Preencha o **Médico examinador**. |
| "Audiometria: informe se é referencial ou sequencial." | Escolha a **Ordem da audiometria**. |
| "Exame ...: descreva o procedimento na observação." | Preencha a **Observação** do exame. |
| "Exame ...: a data do exame não pode ser depois da data do ASO." | Corrija a data. |
| "Informe ao menos um exame realizado (o exame clínico conta)." | Inclua pelo menos o exame clínico. |

## Dúvidas comuns

<details>

<summary>Preciso criar os periódicos um a um?</summary>

Não. Em **Vencimentos**, use **Gerar ASOs periódicos** para criar vários de uma vez. Veja [Acompanhar os vencimentos](acompanhar-vencimentos.md).

</details>

<details>

<summary>Como exporto a lista de ASOs?</summary>

Em **ASOs**, filtre (inclusive pela **Data do ASO**, de uma data a outra) e clique em **Exportar Excel** ou **Exportar PDF**.

</details>

<details>

<summary>Aparece que os GHEs não têm matriz de exames.</summary>

Inclua os exames à mão ou [monte a matriz](montar-matriz-exames.md).

</details>

<details>

<summary>O GHE não tem riscos.</summary>

O ASO sai com "Ausência de riscos ocupacionais específicos.".

</details>

<details>

<summary>Errei um ASO concluído.</summary>

Clique em **Cancelar ASO** e refaça. Dá para cancelar enquanto ele não foi aceito pelo eSocial nem tem recibo informado.

</details>
