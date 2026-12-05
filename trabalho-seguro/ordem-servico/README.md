---
description: "Ordem de Serviço, no Trabalho Seguro do GNRx: a OS da NR-1 de cada colaborador, sempre atualizada."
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

# Introdução às Ordens de SST

**Para que serve:** reunir as ordens de SST da empresa: a Ordem de Serviço da NR-1 de cada colaborador (OS por função), as ordens por serviço (manutenção, serviço elétrico, inspeções), o bloqueio de energias, as preventivas, os comunicados de SST e o cadastro de máquinas.

{% hint style="info" %}
As Ordens de SST são um módulo próprio, com seletor, menu e painel. O menu tem **Estruturas** (com **Máquinas**), **OS por função**, **Ordens por serviço** (Ordens, Nova ordem, Bloqueio de energias e Preventivas), **Comunicados** e **Configurações** (com **Modelos**). Funciona sozinho: você não precisa ter o PGR feito no GNRx.
{% endhint %}

## O que tem no módulo

* **OS por função:** [emitir](os/emitir-os.md) e [colher a ciência](os/registrar-ciencia.md) da OS de cada colaborador.
* **Ordens por serviço:** [abrir](ordens/abrir-ordem.md) e [conduzir](ordens/conduzir-ordem.md) a ordem, com a decisão que bloqueia ou libera a máquina.
* **Bloqueio de energias (LOTO):** [bloquear e liberar](bloqueios/bloquear-energias.md) as energias da máquina.
* **Preventivas:** [planejar](preventivas/planejar-preventiva.md) a manutenção de cada máquina.
* **Comunicados de SST:** [emitir um comunicado](comunicados/emitir-comunicado.md) com a ciência de cada pessoa.
* **Máquinas** e **Modelos:** [cadastrar a máquina](maquinas/cadastrar-maquina.md) e [montar os modelos](modelos/montar-modelo.md), com o formulário em PDF.

## De onde vêm os riscos da OS por função


* **Com o módulo GRO / PGR e o inventário publicado:** os riscos vêm do inventário, com o nível de risco, a exposição e as medidas avaliadas.
* **Sem o GRO / PGR:** os riscos vêm do cadastro de cada GHE, com a fonte, as possíveis lesões e as medidas da biblioteca de agentes. Nesse caso, a OS não mostra nível de risco nem exposição.

Nos dois casos, entram também os EPIs obrigatórios (com a Gestão de EPI), os treinamentos obrigatórios (com Treinamentos) e o texto da OS.

A OS fica pendente sozinha quando muda o cargo ou o GHE do colaborador, quando sai um inventário novo ou quando mudam os riscos do GHE.

## Comece por aqui

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Configurar a OS</strong></td><td>Texto e PGR de referência.</td><td><a href="configuracoes/configurar-os.md">configuracoes/configurar-os.md</a></td></tr><tr><td><strong>Criar um GHE</strong></td><td>Com os riscos do grupo.</td><td><a href="../estruturas/ghes/criar-ghe.md">estruturas/ghes/criar-ghe.md</a></td></tr></tbody></table>

## Tarefas do dia a dia

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Emitir as OS</strong></td><td>Para quem está pendente.</td><td><a href="os/emitir-os.md">os/emitir-os.md</a></td></tr><tr><td><strong>Registrar a ciência</strong></td><td>Assinatura facial ou escrita.</td><td><a href="os/registrar-ciencia.md">os/registrar-ciencia.md</a></td></tr></tbody></table>
