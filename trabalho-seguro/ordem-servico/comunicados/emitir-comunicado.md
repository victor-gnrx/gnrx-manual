---
description: "Mande um comunicado de SST com variáveis para um grupo e colha a ciência de cada pessoa."
icon: bullhorn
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

# Emitir um comunicado de SST

**Para que serve:** mandar um aviso de SST para um grupo (ex.: uso obrigatório do protetor auricular), com o nome e o cargo de cada pessoa no texto, e colher a ciência de cada uma.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de emitir comunicados.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Escreva o comunicado

Clique em **Comunicados › Novo comunicado**. Dê o **Título** e escolha um modelo ou escreva o **Texto próprio**. Use as variáveis, como {{nome}}, {{cargo}}, {{setor}} e {{data}}: cada pessoa recebe os dados dela.

<figure><img src="../../.gitbook/assets/os-comunicado-01.png" alt="Novo comunicado com o Título marcado com 1, as variáveis com 2, os filtros de Quem recebe com 3 e Emitir com 4"><figcaption><p>1: o título. 2: as variáveis. 3: quem recebe. 4: emita.</p></figcaption></figure>
{% endstep %}

{% step %}
### Escolha quem recebe

Em **Quem recebe**, filtre por **Unidades**, **Setores**, **Cargos**, **GHEs**, **Empresas terceiras** ou **Pessoas**. A pessoa recebe se atender a todos os filtros preenchidos; dentro de cada filtro, vale qualquer item escolhido. Ex.: unidade Fábrica com o setor Solda = só a Solda da Fábrica. Sem filtro, vai para todos que você vê. Confira a **Prévia**.
{% endstep %}

{% step %}
### Emita

Clique em **Emitir para** (com o número de pessoas). O texto fica congelado.
{% endstep %}

{% step %}
### Colha a ciência

No comunicado, clique em **Registrar ciência** em cada pessoa (assinatura ou rosto). Cada ciência tem o seu **PDF da ciência**.
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Serve para a integração de terceiros?</summary>

Sim. Use o comunicado de integração da biblioteca GNRx e escolha as **Empresas terceiras**.

</details>

<details>

<summary>Como tiro quem não assinou?</summary>

Em **Mais ações**, clique em **Cancelar as pendentes**. As ciências assinadas continuam valendo.

</details>
