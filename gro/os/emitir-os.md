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

**Para que serve:** entregar a cada colaborador a OS da NR-1 com os riscos, as medidas, os EPIs e os treinamentos dos GHEs dele. A OS fica pendente sozinha quando o cargo, o GHE ou o inventário mudam.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de emitir, coletar a ciência e cancelar Ordens de Serviço.
{% endhint %}

## Antes de começar

* Tenha o inventário da unidade [publicado](../inventario/publicar-inventario.md).
* Coloque cada colaborador em um GHE.

## Passo a passo

{% stepper %}
{% step %}
### Abra as pendências

Clique em **Ordens de Serviço**. Deixe ligado **Só quem precisa de OS**. A coluna **Situação da OS** diz o motivo: sem OS, mudança de função ou novo inventário.

<figure><img src="../.gitbook/assets/gro-os-01.png" alt="Ordens de Serviço com os colaboradores pendentes e o botão de emitir"><figcaption><p>OS pendentes</p></figcaption></figure>
{% endstep %}

{% step %}
### Emita

Escolha a unidade e clique em **Emitir para os pendentes da unidade**. Para alguns colaboradores, marque-os antes.
{% endstep %}

{% step %}
### Confira o resultado

Aparece **Emissão concluída**. Quem não está em nenhum GHE fica de fora e aparece na lista.

<figure><img src="../.gitbook/assets/gro-os-02.png" alt="Janela Emissão concluída com os colaboradores sem GHE"><figcaption><p>Emissão concluída</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Depois, [registre a ciência](registrar-ciencia.md) de cada colaborador.

## Dúvidas comuns

<details>

<summary>Aparece "Sem GHE: inclua em um GHE para gerar a OS".</summary>

Inclua o colaborador em um GHE e emita de novo.

</details>

<details>

<summary>Posso emitir sozinho ao publicar?</summary>

Sim. Ligue **Emitir sozinha ao publicar** em [Matriz e regras](../configuracoes/matriz-e-regras.md).

</details>

<details>

<summary>E a OS antiga?</summary>

Fica como substituída. Cada colaborador tem uma OS valendo.

</details>
