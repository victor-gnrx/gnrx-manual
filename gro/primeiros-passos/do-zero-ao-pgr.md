---
description: "O caminho completo, do cadastro ao PGR publicado e às OS emitidas."
icon: route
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

# Ir do zero ao PGR publicado

**Para que serve:** mostrar, na ordem, tudo o que você faz para ter o PGR de uma unidade publicado e as OS entregues.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador. Eles têm todas as permissões do GRO / PGR.
{% endhint %}

## Antes de começar

* Cadastre a [unidade](../estruturas/unidades/criar-unidade.md), os [cargos](../estruturas/cargos/criar-cargo.md), os [GHEs](../estruturas/ghes/criar-ghe.md) e os [colaboradores](../estruturas/colaboradores/criar-colaborador.md).
* Confira a [matriz de risco](../configuracoes/matriz-e-regras.md). Se não mexer, vale a matriz 5 × 5 padrão da GNRx.

## Passo a passo

{% stepper %}
{% step %}
### Caracterize a unidade

Em **Gerenciamento de riscos › Caracterização**, preencha o estabelecimento (CNAE e grau de risco), o ambiente de cada GHE, as atividades e o CBO de cada cargo e as imagens. Veja [Caracterizar a unidade](../caracterizacao/caracterizar-unidade.md).

<figure><img src="../.gitbook/assets/gro-caracterizacao-02.png" alt="Aba Estabelecimento com o CNAE e o grau de risco pelo quadro da NR-4"><figcaption><p>Caracterização da unidade</p></figcaption></figure>
{% endstep %}

{% step %}
### Crie o rascunho do inventário

Em **Gerenciamento de riscos › Inventário de riscos**, clique em **Novo rascunho** e traga o que já está nos GHEs. Veja [Criar o rascunho](../inventario/criar-rascunho.md).

<figure><img src="../.gitbook/assets/gro-rascunho-02.png" alt="Janela Novo rascunho de inventário com a opção de trazer o que já está nos GHEs"><figcaption><p>Novo rascunho</p></figcaption></figure>
{% endstep %}

{% step %}
### Complete os riscos de cada GHE

Use **Adicionar atividades** para montar os riscos de um GHE de uma vez (trabalho em altura, solda...). Use **Nova linha** para um risco avulso. Veja [Adicionar atividades padrão](../inventario/adicionar-atividades.md).

<figure><img src="../.gitbook/assets/gro-atividades-01.png" alt="Janela Adicionar atividades ao GHE com uma atividade marcada e a prévia dos riscos"><figcaption><p>Adicionar atividades</p></figcaption></figure>
{% endstep %}

{% step %}
### Avalie cada linha

Abra cada linha marcada **a avaliar**. Escolha a célula da matriz e confira as medidas. Clique em **Salvar avaliação**. Veja [Avaliar uma linha](../inventario/avaliar-linha.md).

<figure><img src="../.gitbook/assets/gro-linha-02.png" alt="Matriz de probabilidade por severidade com uma célula marcada"><figcaption><p>Avaliação na matriz</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe o responsável e publique

No cartão **Identificação**, clique em **Editar**, informe o responsável e salve. Clique em **Publicar**. Veja [Publicar o inventário](../inventario/publicar-inventario.md).

<figure><img src="../.gitbook/assets/gro-publicar-02.png" alt="Janela Inventário publicado com o resumo do que foi criado"><figcaption><p>Inventário publicado</p></figcaption></figure>
{% endstep %}

{% step %}
### Emita as OS e colete a ciência

Clique em **Ver OS pendentes** e emita. Depois, registre a ciência de cada colaborador. Veja [Emitir as OS](../os/emitir-os.md).

<figure><img src="../.gitbook/assets/gro-os-01.png" alt="Ordens de Serviço com os colaboradores pendentes e o botão de emitir"><figcaption><p>OS pendentes</p></figcaption></figure>
{% endstep %}

{% step %}
### Trate o plano e baixe o PGR

Cada medida proposta virou uma ação em **Plano de ação**: complete o 5W2H e a nota GUT. No inventário, clique em **Baixar PGR**. Veja [Criar ou completar uma ação](../plano-acao/criar-acao.md) e [Baixar o PGR](../inventario/baixar-pgr.md).

<figure><img src="../.gitbook/assets/gro-acao-01.png" alt="Plano de ação ordenado pela prioridade GUT"><figcaption><p>Plano de ação</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>Preciso fazer tudo de uma vez?</summary>

Não. O rascunho fica guardado. Você pode avaliar as linhas aos poucos e publicar quando terminar.

</details>

<details>

<summary>De quanto em quanto tempo revejo o PGR?</summary>

No prazo de **Revisar a cada (meses)** da [configuração](../configuracoes/matriz-e-regras.md), até 24 meses pela NR-1 (36 com certificação do sistema de gestão de SST ou no PGRTR). A data aparece em **Revisar até**. Para revisar, veja [Abrir uma revisão](../inventario/revisar-inventario.md).

</details>
