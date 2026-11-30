---
description: "Defina o texto da OS, o PGR de referência e a reemissão automática."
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

**Para que serve:** definir o texto que vai em toda OS, citar o PGR da empresa (mesmo feito fora do GNRx) e, com o GRO / PGR, emitir as OS sozinho ao publicar o inventário.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar o texto padrão, a reemissão automática e o PGR de referência da OS.
{% endhint %}

## Antes de começar

* Tenha em mãos quem elaborou o PGR da empresa, a revisão e a data.

## Passo a passo

{% stepper %}
{% step %}
### Abra a configuração

Clique em **Configurações** no menu do módulo Ordem de Serviço.

<figure><img src="../.gitbook/assets/os-configuracao-01.png" alt="Configuração da Ordem de Serviço com o texto, o PGR de referência e a reemissão"><figcaption><p>Configuração da OS</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe o PGR de referência

Preencha quem elaborou o PGR, a revisão e a data. Toda OS passa a citar: "conforme o Programa de Gerenciamento de Riscos (PGR) da empresa, elaborado por ..., revisão ..., de ...". Só entram as partes preenchidas.
{% endstep %}

{% step %}
### Ajuste o texto

Escreva o texto próprio da empresa, com até 10.000 caracteres. Em branco, vale o texto padrão da GNRx.
{% endstep %}

{% step %}
### Ligue a reemissão, se tiver o GRO

Com o módulo GRO / PGR, ligue a reemissão automática: ao publicar o inventário, o GNRx emite a OS de quem ficou pendente na unidade. Sem o GRO, essa opção não aparece.
{% endstep %}

{% step %}
### Salve

Clique em **Salvar**. As próximas OS já saem assim.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>A data do PGR pode ser futura?</summary>

Não. Use a data em que o PGR foi emitido.

</details>

<details>

<summary>As OS já emitidas mudam?</summary>

Não. A configuração vale para as próximas.

</details>
