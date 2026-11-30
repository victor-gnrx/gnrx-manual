---
description: "Manual do módulo eSocial SST do GNRx: todos os eventos de SST no eSocial, a CAT, o afastamento e o S-2240."
icon: file-export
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

# Introdução ao eSocial SST

**Para que serve:** enviar ao eSocial todos os eventos de SST: a CAT (S-2210), o afastamento do acidentado (S-2230), o S-2240 (condições ambientais do trabalho) e o S-2220 (saúde ocupacional, com o ASO), montados a partir do que a empresa já cadastrou.

{% hint style="info" %}
O eSocial SST é um módulo. Ele aparece no seletor de módulos. A tela inicial é o **Painel de eventos**. Em **Eventos** ficam **CATs**, **Nova CAT**, **Afastamentos** e **Condições ambientais (S-2240)**.
{% endhint %}

## A CAT e o afastamento

* **Com o módulo Gestão de Acidentes:** a CAT nasce da ocorrência, como sempre.
* **Sem ele:** abra a [CAT direta](cats/abrir-cat-direta.md). Daí em diante, o fluxo é o mesmo.

## De onde vêm os agentes do S-2240

* **Com o módulo GRO / PGR:** do inventário de riscos publicado, com as medições e as medidas.
* **Sem o GRO / PGR:** dos riscos ligados a cada GHE.

Quem não tem agente nocivo vai como **ausência de agente nocivo** (código 09.01.001).

## Duas formas de enviar

* **Transmitir pela GNRx:** com o certificado A1 da empresa, o mesmo da CAT.
* **Baixar o XML:** a folha ou a contabilidade transmite, e você informa o número do recibo na GNRx.

Com o [envio automático](configuracoes/configurar-esocial-sst.md) ligado, a GNRx transmite sozinha, todo dia, o S-2240 de quem está pendente.

## Saúde ocupacional

Cadastre os exames e os médicos, monte a matriz de exames por GHE, emita ou importe o ASO da clínica, acompanhe os vencimentos e envie o S-2220. Veja [Emitir um ASO](saude/emitir-aso.md).

## Comece por aqui

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Configurar o eSocial SST</strong></td><td>Data, EPC/EPI e responsáveis.</td><td><a href="configuracoes/configurar-esocial-sst.md">configuracoes/configurar-esocial-sst.md</a></td></tr><tr><td><strong>Acompanhar a situação</strong></td><td>Quem está em dia e o que corrigir.</td><td><a href="s2240/acompanhar-situacao.md">s2240/acompanhar-situacao.md</a></td></tr></tbody></table>

## Tarefas do dia a dia

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Conferir a prévia</strong></td><td>O que vai ser declarado.</td><td><a href="s2240/conferir-previa.md">s2240/conferir-previa.md</a></td></tr><tr><td><strong>Transmitir pela GNRx</strong></td><td>Com o certificado A1.</td><td><a href="s2240/transmitir.md">s2240/transmitir.md</a></td></tr><tr><td><strong>Baixar o XML</strong></td><td>Para a folha transmitir.</td><td><a href="s2240/baixar-xml.md">s2240/baixar-xml.md</a></td></tr><tr><td><strong>Abrir uma CAT direta</strong></td><td>Sem o módulo de Acidentes.</td><td><a href="cats/abrir-cat-direta.md">cats/abrir-cat-direta.md</a></td></tr><tr><td><strong>Emitir um ASO</strong></td><td>Com os exames da matriz.</td><td><a href="saude/emitir-aso.md">saude/emitir-aso.md</a></td></tr><tr><td><strong>Vencimentos dos exames</strong></td><td>Quem está vencido ou a vencer.</td><td><a href="saude/acompanhar-vencimentos.md">saude/acompanhar-vencimentos.md</a></td></tr><tr><td><strong>Painel de eventos</strong></td><td>Todos os envios ao eSocial.</td><td><a href="eventos/painel-de-eventos.md">eventos/painel-de-eventos.md</a></td></tr></tbody></table>
