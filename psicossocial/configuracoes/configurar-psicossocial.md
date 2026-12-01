---
description: "Defina o corte mínimo de respostas por grupo e a matriz de risco do Psicossocial."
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

# Configurar o Psicossocial

**Para que serve:** definir o corte mínimo de respostas por grupo, o template do convite por WhatsApp e, sem o GRO / PGR, a matriz de risco do módulo.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de alterar o corte mínimo de respostas e a matriz do Psicossocial.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Abra a configuração

No módulo Psicossocial, abra **Configurações**.

<figure><img src="../.gitbook/assets/psico-configuracao-01.png" alt="Configuração do Psicossocial com o corte mínimo de respostas"><figcaption><p>Configuração</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste o corte mínimo

Informe o número mínimo de respostas para um grupo mostrar resultado, de 3 a 50. O padrão é 5.
{% endstep %}

{% step %}
### Ajuste a matriz, se não tiver o GRO

Sem o módulo GRO / PGR, ajuste a matriz de risco do módulo. Para voltar à matriz da GNRx, clique em **Voltar ao padrão**. Com o GRO, a matriz é a dele, e essa parte não aparece.
{% endstep %}

{% step %}
### Informe o template do WhatsApp, se for usar

Em **Convite por WhatsApp**, informe o **Nome do template** aprovado pela Meta (ex.: convite_pesquisa_trabalho), com os parâmetros nome e link. Vazio, o convite sai só por e-mail.
{% endstep %}

{% step %}
### Defina o que o supervisor vê no app

Em **App do colaborador**, ligue ou desligue **Supervisor vê quem da equipe falta responder**. Ligado (o padrão), o supervisor vê os nomes de quem falta, sempre com uma orientação para incentivar sem pressionar. Desligado, ele vê só quantos responderam e pode mandar um lembrete.
{% endstep %}

{% step %}
### Salve

Salve. O corte vale para as campanhas abertas daqui em diante.
{% endstep %}
{% endstepper %}

## Deu errado?

{% hint style="warning" %}
**"O corte mínimo vai de 3 a 50 respostas por grupo."**: informe um número nessa faixa.
{% endhint %}

## Dúvidas comuns

<details>

<summary>Mudar o corte muda uma campanha aberta?</summary>

Não. O corte fica travado na abertura da campanha.

</details>

<details>

<summary>Qual corte usar?</summary>

Quanto maior, mais protegido o anonimato. O padrão de 5 é um bom equilíbrio.

</details>
