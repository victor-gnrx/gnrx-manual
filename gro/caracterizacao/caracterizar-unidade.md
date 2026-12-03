---
description: "Descreva o estabelecimento para o PGR: CNAE, grau de risco, horário e efetivo."
icon: building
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

# Caracterizar a unidade

**Para que serve:** descrever o estabelecimento no PGR, antes do inventário de riscos: CNAE, grau de risco, atividade, horário, efetivo e plano de emergência.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar e editar o rascunho do inventário de riscos.
{% endhint %}

## Antes de começar

* Cadastre a [unidade](../estruturas/unidades/criar-unidade.md). Nome, endereço e CNPJ vêm do cadastro dela.

## Passo a passo

{% stepper %}
{% step %}
### Abra a unidade

Clique em **Gerenciamento de riscos › Caracterização** e escolha a unidade.

<figure><img src="../.gitbook/assets/gro-caracterizacao-01.png" alt="Tela Caracterização com a lista de unidades e a primeira em destaque"><figcaption><p>Escolha a unidade</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe o CNAE

Na aba **Estabelecimento**, digite a **CNAE (classe)** com 5 dígitos (ex.: 33.13-9). O GNRx consulta o quadro da NR-4 e sugere o **Grau de risco**.

<figure><img src="../.gitbook/assets/gro-caracterizacao-02.png" alt="Aba Estabelecimento com a CNAE marcada com 1 e o Grau de risco com 2"><figcaption><p>1: digite a CNAE. 2: o grau de risco sugerido.</p></figcaption></figure>
{% endstep %}

{% step %}
### Complete e salve

Preencha **Atividade principal**, **Horário de trabalho**, **Efetivo previsto**, **Plano de emergência** e **Observações**. Clique em **Salvar**. Aparece "Caracterização salva. O CNAE e o grau de risco valem também para a CIPA.".
{% endstep %}
{% endstepper %}

Depois, descreva o [ambiente de cada GHE](caracterizar-ghe.md), os [cargos](descrever-cargos.md) e envie as [imagens](enviar-imagens.md).

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe a classe CNAE com 5 dígitos (ex.: 33.13-9)." | Digite os 5 dígitos da classe. |
| "O grau difere do quadro da NR-4 para este CNAE (grau 3): informe a justificativa." | Preencha a **Justificativa do grau de risco** ou volte ao grau do quadro. |
| "Esta classe não está no quadro da NR-4: escolha o grau de risco." | Escolha o grau e escreva a justificativa. |

## Dúvidas comuns

<details>

<summary>Por que o nome e o endereço não dão para mudar aqui?</summary>

Eles vêm do cadastro. Para mudar, [edite a unidade](../estruturas/unidades/editar-unidade.md) em **Estruturas**.

</details>

<details>

<summary>O CNAE vale para a CIPA também?</summary>

Sim. O CNAE e o grau de risco são os mesmos nos dois módulos.

</details>
