---
description: "Ajuste a matriz de risco da Ergonomia, quando a empresa não tem o GRO."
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

# Configurar a Ergonomia

**Para que serve:** definir a matriz de risco usada nas AEPs quando a empresa não tem o módulo GRO / PGR, e o porte e o grau de risco da empresa.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar e publicar as ferramentas da empresa e alterar a configuração da Ergonomia.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Abra a configuração

Na Ergonomia, abra a configuração. Com o GRO / PGR, as AEPs novas usam a matriz dele, e a tela avisa.

<figure><img src="../.gitbook/assets/ergo-configuracao-01.png" alt="Configuração da ergonomia com o Porte marcado com 1, o Grau de risco com 2 e Salvar com 3"><figcaption><p>1: porte. 2: grau de risco. 3: salve.</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste a matriz

O padrão é 3 × 3: probabilidade baixa, média e alta; severidade leve, moderada e grave; níveis baixo, moderado, alto e muito alto. Use de 3 a 5 graus em cada eixo.

Antes da matriz, em **Porte e grau de risco**, escolha o **Porte da empresa** (**Média ou grande** ou **ME ou EPP**) e o **Grau de risco (NR-4)**. ME ou EPP de grau 1 ou 2 recebe, na AET, o aviso de que ela pode não ser obrigatória (NR-17, item 17.3.4). Salve.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Mudar a matriz muda as AEPs?</summary>

Não. Cada AEP fica com a matriz do primeiro fator gravado, ou da conclusão.

</details>
