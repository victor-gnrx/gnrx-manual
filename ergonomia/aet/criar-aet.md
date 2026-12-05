---
description: "Abra a AET de uma situação de trabalho a partir da AEP, de uma doença do trabalho ou de atestados repetidos."
icon: magnifying-glass-chart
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

# Abrir uma AET

**Para que serve:** abrir a Análise Ergonômica do Trabalho (AET), que aprofunda uma situação de trabalho (NR-17, itens 17.3.2 e 17.3.3), e registrar as etapas da análise.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar, editar, concluir e revisar as AEPs, a escuta, os fatores, as ferramentas aplicadas e o plano de ação.
{% endhint %}

## Antes de começar

* Veja a seção **Pedem AET**, no topo de **Ergonomia › AETs**: as AEPs concluídas que indicam AET, as doenças do trabalho dos últimos 24 meses (Gestão de Acidentes) e os atestados osteomusculares ou do trabalho dos últimos 12 meses (Saúde Ocupacional).

## Passo a passo

{% stepper %}
{% step %}
### Escolha a origem

Clique em **Abrir AET** numa sugestão de **Pedem AET**: a origem fica travada e o resto vem preenchido. Ou clique em **Nova AET** e escolha em **Por que a AET**: **Uma AEP**, **Dados de saúde** ou **Outro motivo**. A origem sugere o **Motivo (NR-17, 17.3.2)**:

* **AEP concluída:** alínea a). A AEP entra ligada sozinha;
* **doença do trabalho** (Gestão de Acidentes): alínea d);
* **dados de saúde** (atestados repetidos): alínea c). Em **O que os dados de saúde mostram**, descreva (ex.: 4 atestados osteomusculares no setor X);
* **outro motivo:** escolha o motivo e diga **De onde veio a demanda**.

<figure><img src="../.gitbook/assets/ergo-aet-01.png" alt="Seção Pedem AET com o botão Abrir AET marcado com 1 e o botão Nova AET marcado com 2"><figcaption><p>1: abrir pela sugestão. 2: criar à mão.</p></figcaption></figure>
{% endstep %}

{% step %}
### Descreva a situação

Informe a **Unidade**, o **Setor** e a **Situação analisada** e clique em **Criar AET**. Na aba **Identificação**, complete o cargo, o GHE, os **Trabalhadores na situação** e o **Profissional responsável** e clique em **Salvar identificação**. Na aba **AEPs e fatores**, use **Ligar AEPs** para ligar as AEPs que a AET aprofunda.
{% endstep %}

{% step %}
### Registre as etapas

Na aba **Etapas**, escreva as seis etapas do 17.3.3 (o contador mostra quantas estão preenchidas) e clique em **Salvar etapas**:

* a) a demanda;
* b) o funcionamento da organização e da atividade;
* c) os métodos, com a justificativa;
* d) o diagnóstico;
* e) as recomendações;
* f) a restituição aos trabalhadores, com **Restituída em** e **Trabalhadores presentes**.
{% endstep %}
{% endstepper %}

Depois, [conclua a AET](concluir-aet.md).

## Dúvidas comuns

<details>

<summary>E os fatores de risco?</summary>

Ficam nas AEPs. A AET mostra os fatores das AEPs ligadas. Se a AET muda a avaliação dos riscos, revise a AEP e leve os fatores ao inventário de novo.

</details>

<details>

<summary>A empresa é pequena. Precisa de AET?</summary>

Com **ME ou EPP** e o grau de risco 1 ou 2 na [configuração](../configuracoes/configurar-ergonomia.md), a AET aberta pelas alíneas a) ou b) mostra no resumo o aviso de que ela pode não ser obrigatória (17.3.4). É só um aviso: a AET segue normal.

</details>
