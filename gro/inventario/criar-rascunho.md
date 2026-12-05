---
description: "Comece o inventário de riscos de uma unidade, trazendo o que já está nos GHEs."
icon: file-circle-plus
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

# Criar o rascunho do inventário

**Para que serve:** começar o inventário de riscos de uma unidade. No primeiro, o GNRx traz os riscos, os EPIs e os treinamentos que já estão nos GHEs.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar e editar o rascunho do inventário de riscos.
{% endhint %}

## Antes de começar

* Cadastre os [GHEs](../estruturas/ghes/criar-ghe.md) da unidade, com os colaboradores.
* Se quiser, [caracterize a unidade](../caracterizacao/caracterizar-unidade.md) antes.

## Passo a passo

{% stepper %}
{% step %}
### Clique em Novo rascunho

Clique em **Gerenciamento de riscos › Inventário de riscos** e depois em **Novo rascunho**.

<figure><img src="../.gitbook/assets/gro-rascunho-01.png" alt="Lista de inventários de riscos com o botão Novo rascunho em destaque"><figcaption><p>Inventário de riscos</p></figcaption></figure>
{% endstep %}

{% step %}
### Escolha a unidade

Escolha a **Unidade**. Deixe marcado **Trazer o que já está nos GHEs da unidade**. Clique em **Criar rascunho**.

<figure><img src="../.gitbook/assets/gro-rascunho-02.png" alt="Janela Novo rascunho de inventário com a Unidade marcada com 1, a opção de trazer dos GHEs com 2 e Criar rascunho com 3"><figcaption><p>1: a unidade. 2: traga o que já está nos GHEs. 3: crie.</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira o que veio

Aparece "Rascunho criado com ... linhas. Avalie cada uma antes de publicar.". Cada risco do GHE vira uma linha **a avaliar**, já com o texto da biblioteca de agentes. O EPI do risco entra como medida de EPI implantada, e o treinamento do GHE como medida administrativa.
{% endstep %}
{% endstepper %}

Depois, [adicione atividades padrão](adicionar-atividades.md) ou [avalie cada linha](avaliar-linha.md).

## Dúvidas comuns

<details>

<summary>A unidade já tem inventário publicado. E agora?</summary>

O rascunho novo é uma revisão: ele começa como cópia da versão vigente. Veja [Abrir uma revisão](revisar-inventario.md).

</details>

<details>

<summary>A CIPA levantou riscos com os trabalhadores. Aparecem aqui?</summary>

Sim. No inventário, o bloco **Percepção dos trabalhadores (CIPA)** mostra as situações que os trabalhadores percebem e o inventário não tem, com os relatos. Filtre por **Levantamento** e, em **Mostrar**, escolha **Só o que falta no inventário** ou **Todas as percepções**. O bloco vem aberto no rascunho e recolhido na versão vigente.

</details>

<details>

<summary>Posso ter dois rascunhos na mesma unidade?</summary>

Não. Cada unidade tem um rascunho por vez. Abra o que já existe.

</details>

<details>

<summary>Um GHE ganhou riscos depois que criei o rascunho.</summary>

Clique em **Trazer dos GHEs**. Aparece "Riscos dos GHEs que faltavam foram trazidos como pendentes de avaliação.".

</details>
