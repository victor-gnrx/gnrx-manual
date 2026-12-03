---
description: "Defina o texto da OS, o PGR de referência e a emissão automática."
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

# Configurar a Ordem de Serviço

**Para que serve:** definir o texto que vai em toda OS, citar o PGR da empresa (mesmo feito fora do GNRx) e deixar a GNRx emitir as OS sozinha.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar o texto padrão, a reemissão automática e o PGR de referência da OS.
{% endhint %}

## Antes de começar

* Tenha em mãos quem elaborou o PGR da empresa, a revisão e a data.

## Passo a passo

{% stepper %}
{% step %}
### Abra a configuração

Clique em **Configurações › Configuração da OS**.

<figure><img src="../../.gitbook/assets/os-configuracao-01.png" alt="Configuração da OS com Emitir automaticamente marcado com 1 e o PGR de referência com 2"><figcaption><p>1: a emissão automática. 2: o PGR de referência.</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe o PGR de referência

Em **PGR de referência**, preencha **Elaborado por**, **Revisão** e **Data**. A prévia mostra a frase que entra em toda OS, em **Orientações**: "Conforme o Programa de Gerenciamento de Riscos (PGR) da empresa, elaborado por ..., revisão ..., de dd/mm/aaaa.". Só entram as partes preenchidas.
{% endstep %}

{% step %}
### Ajuste o texto

Em **Texto da OS**, ligue **Texto próprio da empresa** e escreva o texto, com até 10.000 caracteres. Desligado, vale o texto padrão da GNRx.
{% endstep %}

{% step %}
### Confira a emissão automática

Em **Emissão da OS por função**, **Emitir automaticamente** vem ligado e vale com ou sem o GRO / PGR. De hora em hora, a GNRx emite sozinha a OS do colaborador admitido e de quem mudou de cargo, de GHE ou de riscos. Com o GRO, ela também emite quando sai uma versão nova do inventário. Desligada, a emissão é só pelo botão, em **Ordens de Serviço**.
{% endstep %}

{% step %}
### Ajuste as outras opções

* **Revisar antes de emitir:** a emissão automática e o **Emitir para os pendentes da unidade**, sem ninguém marcado, geram rascunho, para alguém revisar e emitir. Nesses dois casos, quem tem a OS editada à mão também recebe rascunho. Com colaboradores marcados, a OS sai direto para todos da lista.
* **Prefixo:** vai no código da OS (ex.: OS-12). A numeração é uma só na empresa.
* **Modelo padrão:** o modelo de OS por função usado quando nem o GHE nem o cargo têm modelo. Ou **Só o texto padrão**.
* **Desbloqueio da máquina:** **Só por ordem** ou **Também à mão**, por quem pode cuidar das máquinas, com justificativa.
{% endstep %}

{% step %}
### Salve

Clique em **Salvar**. As próximas OS já saem assim.

{% hint style="warning" %}
A emissão automática só começa depois que a configuração for salva uma vez. Enquanto isso, aparece "Ainda não salva: a emissão automática só começa depois que a configuração for salva uma vez. Confira e salve.", e o **Salvar** fica liberado mesmo sem mudança. O painel também avisa, com o link **Abrir a configuração**.
{% endhint %}
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>A data do PGR pode ser futura?</summary>

Não. Use a data em que o PGR foi emitido.

</details>

<details>

<summary>Quem fica de fora da emissão automática?</summary>

Quem está sem GHE. Ele aparece na situação da OS até ser incluído num GHE.

</details>

<details>

<summary>As OS já emitidas mudam?</summary>

Não. A configuração vale para as próximas.

</details>
