---
description: "Emita a Ordem de Serviço de quem está sem OS ou com a OS desatualizada."
icon: file-signature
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

# Emitir as Ordens de Serviço

**Para que serve:** entregar a cada colaborador a OS da NR-1 com os riscos, as medidas, os EPIs e os treinamentos dos GHEs dele.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de emitir, coletar a ciência e cancelar Ordens de Serviço.
{% endhint %}

## Antes de começar

* Coloque cada colaborador em um [GHE](../../estruturas/ghes/criar-ghe.md).
* Sem o módulo GRO / PGR, cadastre os riscos de cada GHE. A OS sai deles: a tela mostra "Os riscos da OS vêm do cadastro de cada GHE." e o link **Conferir os riscos dos GHEs**.
* Se quiser, [configure a OS](../configuracoes/configurar-os.md) com o texto e o PGR de referência.

## Passo a passo

{% stepper %}
{% step %}
### Abra as pendências

Clique em **OS por função › Situação dos colaboradores**. A coluna **Riscos vêm de** mostra **Inventário do PGR** ou **Cadastro do GHE**. A coluna **Situação da OS** diz o motivo: sem OS, mudança de função, novo inventário ou **Mudaram os riscos do GHE**.

<figure><img src="../../.gitbook/assets/os-emitir-01.png" alt="Ordens de Serviço com a chave Só quem precisa de OS nova marcada com 1 e Emitir para todos os pendentes com 2"><figcaption><p>1: só quem precisa de OS nova. 2: emita para todos.</p></figcaption></figure>
{% endstep %}

{% step %}
### Emita

Escolha a unidade e clique em **Emitir para os pendentes da unidade**. Para alguns colaboradores, marque-os antes.
{% endstep %}

{% step %}
### Confira o resultado

Aparece o total (ex.: "12 OS emitidas"). Quem não está em nenhum GHE fica de fora e aparece em **Ficaram de fora, sem GHE**, com o link **Incluir em um GHE**.

<figure><img src="../../.gitbook/assets/os-emitir-02.png" alt="Janela com o total de OS emitidas, quem ficou de fora sem GHE e o link Incluir em um GHE em destaque"><figcaption><p>Resultado da emissão</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Depois, [registre a ciência](registrar-ciencia.md) de cada colaborador.

## Dúvidas comuns

<details>

<summary>Aparece "Sem GHE: inclua em um GHE para gerar a OS".</summary>

Inclua o colaborador em um GHE e emita de novo.

</details>

<details>

<summary>Por que a OS não mostra o nível de risco?</summary>

Porque os riscos vieram do cadastro do GHE, que não avalia o risco. Com o módulo GRO / PGR e o inventário publicado, a OS traz o nível e a exposição.

</details>

<details>

<summary>Quero escrever a OS de alguém à mão.</summary>

Clique em **Nova OS**, escolha a pessoa e de onde a OS começa: **Dos GHEs do colaborador** (pronta, para revisar), **De um modelo** (você escreve os riscos) ou **Em branco**. A OS nasce em **Rascunho**: revise os riscos, os EPIs, os treinamentos e as orientações e clique em **Emitir OS**. Ao emitir, ela ganha número e código e fica congelada. A OS editada à mão ganha o selo **Editada**. Na emissão automática e na emissão para os pendentes sem ninguém marcado, ela vira rascunho, para não perder o que foi escrito. Com a pessoa marcada, a OS sai direto.

</details>

<details>

<summary>Preciso emitir sempre pelo botão?</summary>

Não. Com a emissão automática ligada (o padrão), a GNRx emite sozinha, de hora em hora, a OS de quem foi admitido ou mudou de cargo, GHE ou riscos. O botão serve para emitir na hora. Veja [Configurar a Ordem de Serviço](../configuracoes/configurar-os.md).

</details>

<details>

<summary>E a OS antiga?</summary>

Fica como substituída, na aba **Emitidas**. Cada colaborador tem uma OS valendo.

</details>
