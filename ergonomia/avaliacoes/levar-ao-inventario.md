---
description: "Leve os fatores da AEP ao inventário do GRO ou aos riscos do GHE."
icon: arrow-right-to-bracket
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

# Levar os fatores ao inventário

**Para que serve:** levar os fatores da AEP concluída para o inventário de riscos do GRO / PGR ou, sem ele, para os riscos do GHE (NR-17, item 17.3.5).

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar, editar, concluir e revisar as AEPs, a escuta, os fatores, as ferramentas aplicadas e o plano de ação.
{% endhint %}

## Antes de começar

* [Conclua a AEP](concluir-aep.md), com o GHE informado.
* Com o GRO / PGR, abra a revisão do inventário da unidade.

## Passo a passo

{% stepper %}
{% step %}
### Leve ao inventário

Na AEP concluída, clique em **Integrar ao GRO**. Se a AEP já foi integrada, o botão passa a **Integrar de novo**.

<figure><img src="../.gitbook/assets/ergo-integrar-01.png" alt="Janela Fatores integrados com o botão Abrir o inventário em destaque"><figcaption><p>Fatores integrados</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira o resultado

A janela **Fatores integrados** diz quantos riscos entraram e quantos já estavam lá. Com o GRO / PGR, clique em **Abrir o inventário** para ver as linhas. Sem GHE na AEP, a janela se chama **Integração manual**.

* **Com o GRO / PGR:** cada risco entra como linha no rascunho do inventário, com o fator de maior nível. As ações concluídas entram como medida implantada.
* **Sem o GRO / PGR:** os riscos entram nos riscos do GHE, e a OS passa a citá-los.
* **AEP sem GHE:** nada é gravado. A lista mostra o que incluir à mão.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "O inventário da unidade não está em revisão" | Clique em **Abrir os inventários do GRO**, abra a revisão do inventário da unidade e volte aqui. |
| "A AEP não tem fatores identificados: não há o que levar ao inventário ou ao GHE." | Não há o que levar. |

## Dúvidas comuns

<details>

<summary>Posso levar de novo?</summary>

Sim. Só acrescenta: o que já estava fica como está.

</details>
