---
description: "Gere o relatório de aposentadoria especial para a folha, com o grau de exposição de cada colaborador."
icon: money-check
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

# Gerar o relatório para a folha

**Para que serve:** passar à folha de pagamento quem tem direito a aposentadoria especial, com o grau de exposição, o tempo e a alíquota adicional de cada colaborador.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de visualizar o LTCAT e o relatório de aposentadoria especial.
{% endhint %}

## Antes de começar

* [Emita o LTCAT](emitir-ltcat.md) da unidade.

## Passo a passo

{% stepper %}
{% step %}
### Abra o relatório

No LTCAT, clique em **Relatório para a folha**. Abre **Aposentadoria especial na folha**. Leia o aviso do topo e, se quiser, filtre pelo **Grau**.

<figure><img src="../.gitbook/assets/gro-ltcat-folha-01.png" alt="Tela Aposentadoria especial na folha com os totais por tempo marcados com 1, o botão PPP com 2 e Exportar CSV com 3"><figcaption><p>1: quantos em 15, 20 e 25 anos, com a alíquota. 2: o PPP do colaborador. 3: exporte.</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira

Cada colaborador lotado num GHE do laudo aparece com o cargo, o GHE, o grau de exposição, o tempo, a alíquota adicional e os agentes. Quem está em mais de um GHE leva o maior grau.
{% endstep %}

{% step %}
### Exporte

Clique em **Exportar CSV** e mande para a folha. Para o PPP de alguém, clique em **PPP** na linha dele.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>O que é o grau de exposição?</summary>

É o código do eSocial: 1 não enseja; 2 é 15 anos (alíquota de 12%); 3 é 20 anos (9%); 4 é 25 anos (6%).

</details>
