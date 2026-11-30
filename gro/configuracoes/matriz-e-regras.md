---
description: "Ajuste a matriz de risco, o prazo de revisão, a OS e o que vai para o GHE ao publicar."
icon: table-cells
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

# Ajustar a matriz e as regras

**Para que serve:** definir a matriz de risco da empresa, o prazo de revisão do inventário, o texto e a emissão da OS e o que a publicação leva para os GHEs.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar a matriz de risco e as regras do GRO / PGR.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Abra as regras

Clique em **Configurações › Matriz e regras**. Sem ajuste, vale a configuração padrão da GNRx.

<figure><img src="../.gitbook/assets/gro-matriz-01.png" alt="Tela Matriz e regras com a matriz de risco e os níveis"><figcaption><p>Matriz e regras</p></figcaption></figure>
{% endstep %}

{% step %}
### Monte a matriz

Em **Matriz de risco**, use de 3 a 5 graus de probabilidade e de severidade. Em **Níveis**, dê o nome, a cor, **Até (pontos)**, **O que fazer neste nível** e marque **Exige medida** quando o nível pedir pelo menos uma medida.
{% endstep %}

{% step %}
### Ajuste as regras

Em **Revisão do inventário**, informe **Revisar a cada (meses)**: até 24. Se a empresa tem certificação do sistema de gestão de SST, preencha **Certificação do sistema de gestão de SST (opcional)**: aí a revisão vai até 36 meses. Em **Ordem de Serviço**, ligue **Emitir sozinha ao publicar** e, se quiser, o **Texto próprio da empresa**. Em **O que vai para o GHE ao publicar**, escolha **Itens de proteção** e **Treinamentos**.
{% endstep %}

{% step %}
### Salve

Clique em **Salvar**. Aparece "Configuração salva. Rascunhos abertos só usam a matriz nova se você pedir.".
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "O último nível precisa cobrir a pontuação máxima (25)." | Aumente o **Até (pontos)** do último nível. |
| "A pontuação máxima dos níveis precisa ser crescente." | Coloque os níveis do menor para o maior. |
| "Dê nome a todos os graus de probabilidade e de severidade." | Preencha os nomes que faltam. |

## Dúvidas comuns

<details>

<summary>Mudar a matriz muda o PGR publicado?</summary>

Não. A versão publicada fica como foi avaliada.

</details>

<details>

<summary>O PGRTR da NR-31 revisa a cada 3 anos. Como faço?</summary>

Use o modelo pronto do PGRTR em [Modelo do PGR](modelo-pgr.md). Com ele, a revisão vai até 36 meses.

</details>
