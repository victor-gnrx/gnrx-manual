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

<figure><img src="../.gitbook/assets/psico-configuracao-01.png" alt="Configuração do Psicossocial com o Corte mínimo marcado com 1, O que o supervisor vê no app com 2 e Conectar o WhatsApp com 3"><figcaption><p>1: o corte mínimo de respostas. 2: o que o supervisor vê. 3: conecte o WhatsApp para os convites.</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste o corte mínimo
Em **Anonimato e participação**, ajuste o **Corte mínimo** com **−** e **+**: o número mínimo de respostas para um grupo mostrar resultado, de 3 a 50. O padrão é 5.
{% endstep %}

{% step %}
### Defina o que o supervisor vê no app
Em **O que o supervisor vê no app**, escolha **Só a contagem** ou **Nomes de quem falta**. Para mostrar os nomes, confirme em **Mostrar ao supervisor quem falta?** com **Estou ciente, ligar**: oriente o supervisor a incentivar, nunca a cobrar. Ninguém vê o que alguém respondeu, em nenhum caso. Em **Lembrete ao supervisor**, escolha de quanto em quanto tempo ele recebe no app um lembrete para incentivar a equipe: 12, 24, 48 ou 72 horas.
{% endstep %}

{% step %}
### Configure o convite pelo WhatsApp, se for usar
Em **Convites**, sem o WhatsApp da empresa conectado, clique em **Conectar o WhatsApp**. Com ele conectado, informe em **Convite pelo WhatsApp** o nome do template aprovado pela Meta (ex.: convite_pesquisa_trabalho). Vazio, o convite sai por e-mail e, para quem não tem e-mail nem telefone, pelo código impresso.
{% endstep %}

{% step %}
### Ajuste a matriz, se não tiver o GRO
Em **Matriz de risco**, sem o módulo GRO / PGR, ajuste a matriz do módulo. Para voltar à matriz da GNRx, clique em **Voltar ao padrão**. Com o GRO, a matriz é a dele: clique em **Abrir a matriz do GRO** para mudar lá.
{% endstep %}

{% step %}
### Salve
Clique em **Salvar alterações**. As mudanças valem para as campanhas abertas daqui em diante.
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
