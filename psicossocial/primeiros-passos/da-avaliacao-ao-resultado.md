---
description: "O caminho completo de uma avaliação psicossocial, do planejamento ao resultado."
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

# Ir da avaliação ao resultado

**Para que serve:** mostrar, na ordem, tudo o que você faz numa avaliação psicossocial.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador. Eles têm todas as permissões do Psicossocial.
{% endhint %}

## Antes de começar

* Cadastre a [unidade](../estruturas/unidades/criar-unidade.md), os [GHEs](../estruturas/ghes/criar-ghe.md) e os [colaboradores](../estruturas/colaboradores/criar-colaborador.md), com a lotação.
* Confira o [corte mínimo](../configuracoes/configurar-psicossocial.md). O padrão é 5 respostas por grupo.

## Passo a passo

{% stepper %}
{% step %}
### Cadastre o questionário

Cadastre e publique o questionário que a empresa usa. Veja [Cadastrar um questionário](../questionarios/cadastrar-questionario.md).

<figure><img src="../.gitbook/assets/psico-questionario-01.png" alt="Questionário HSE-IT do catálogo com as abas marcadas com 1, as dimensões com 2 e Ajustes do cálculo com 3"><figcaption><p>1: Perguntas, Escalas de resposta e Sobre o questionário. 2: as dimensões. 3: como a nota da dimensão é calculada.</p></figcaption></figure>
{% endstep %}

{% step %}
### Crie a avaliação

Escolha a unidade, o recorte (de preferência o GHE) e os grupos. Informe o responsável técnico. Veja [Criar uma avaliação](../avaliacoes/criar-avaliacao.md).

<figure><img src="../.gitbook/assets/psico-avaliacao-01.png" alt="Nova avaliação com a Unidade marcada com 1, Avaliar por com 2, os Grupos com 3 e Criar avaliação com 4"><figcaption><p>1: a unidade. 2: o recorte (use o GHE). 3: os grupos que entram. 4: crie a avaliação.</p></figcaption></figure>
{% endstep %}

{% step %}
### Abra o questionário e distribua os códigos

Crie a campanha, abra e entregue os códigos ou os links. Veja [Abrir o questionário](../campanhas/abrir-campanha.md).

<figure><img src="../.gitbook/assets/psico-campanha-02.png" alt="Janela dos códigos gerados com Imprimir, Baixar CSV e Copiar marcados com 1 e Já guardei os códigos com 2"><figcaption><p>1: imprima, baixe ou copie os códigos. 2: confirme só depois de guardar.</p></figcaption></figure>
{% endstep %}

{% step %}
### Faça o levantamento qualitativo

Registre a observação, a entrevista ou a oficina, principalmente nos grupos pequenos. Veja [Registrar um levantamento](../avaliacoes/registrar-levantamento.md).

<figure><img src="../.gitbook/assets/psico-levantamento-01.png" alt="Novo levantamento com Grupo e Método marcados com 1, a situação de um fator com 2 e Imprimir roteiro com 3"><figcaption><p>1: o grupo e o método. 2: a situação de cada fator. 3: o roteiro para conduzir a conversa.</p></figcaption></figure>
{% endstep %}

{% step %}
### Encerre e veja o resultado

Acompanhe a adesão, encerre a campanha e veja o resultado por grupo. Veja [Acompanhar a adesão](../campanhas/acompanhar-adesao.md) e [Ver o resultado](../campanhas/ver-resultado.md).

<figure><img src="../.gitbook/assets/psico-resultado-01.png" alt="Resultado por dimensão com as notas por grupo marcadas com 1, a legenda com 2 e Registrar devolutiva com 3"><figcaption><p>1: a nota de cada dimensão em cada grupo, na cor da situação. 2: a legenda. 3: registre a devolutiva depois de apresentar.</p></figcaption></figure>
{% endstep %}

{% step %}
### Analise cada fator

O responsável técnico decide, por fator e grupo, se o risco está presente ou não identificado, com justificativa. Veja [Fazer a análise técnica](../avaliacoes/analisar-fatores.md).

<figure><img src="../.gitbook/assets/psico-analise-01.png" alt="Aba Análise com os indicadores da unidade marcados com 1, uma célula com 2 e os botões Preencher pela evidência, Pedir à Norma e Levar ao inventário do GRO com 3"><figcaption><p>1: os indicadores da unidade nos últimos 12 meses. 2: clique na célula para analisar. 3: rascunhos e envio ao inventário.</p></figcaption></figure>
{% endstep %}

{% step %}
### Leve ao inventário e monte o plano

Leve os fatores presentes ao inventário do GRO ou aos riscos do GHE. Crie as ações por fator e grupo. Veja [Levar ao inventário](../avaliacoes/levar-ao-inventario.md) e [Criar o plano de ação](../avaliacoes/plano-de-acao.md).

<figure><img src="../.gitbook/assets/psico-plano-01.png" alt="Plano de ação com Nova ação marcada com 1 e a situação de uma ação com o lápis de editar com 2"><figcaption><p>1: inclua uma ação. 2: a situação da ação; clique no lápis para editar.</p></figcaption></figure>
{% endstep %}

{% step %}
### Registre a participação e conclua

Registre a consulta ou a devolutiva aos trabalhadores e conclua a avaliação. Veja [Registrar a participação](../avaliacoes/registrar-participacao.md) e [Concluir uma avaliação](../avaliacoes/concluir-avaliacao.md).

<figure><img src="../.gitbook/assets/psico-participacao-01.png" alt="Registrar participação com Tipo, Data e Participantes marcados com 1, O que aconteceu com 2 e Registrar com 3"><figcaption><p>1: o tipo, a data e quantas pessoas. 2: o que aconteceu, sem nomes. 3: registre.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Depois de concluir, [baixe a AEP psicossocial](../avaliacoes/baixar-aep.md), o documento da NR-17. Para medir o efeito das medidas, [reaplique a avaliação](../avaliacoes/reaplicar-avaliacao.md).
