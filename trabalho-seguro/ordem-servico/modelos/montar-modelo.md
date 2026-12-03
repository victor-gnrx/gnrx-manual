---
description: "Monte os modelos de ordem, de OS por função e de comunicado, e o formulário em PDF."
icon: pen-ruler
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

# Montar um modelo

**Para que serve:** definir como são as ordens por serviço, as OS por função e os comunicados da empresa: cabeçalho, checklist, equipe, decisão e como sai o PDF.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de criar, editar, copiar, importar, ativar e ligar modelos.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Escolha como começar

Clique em **Configurações › Modelos** e em **Novo modelo**. Escolha:

* **A partir de um modelo da GNRx:** a Ordem de Manutenção NR-12, a OS NR-10, as inspeções (andaime, linha de vida, empilhadeira, PTA, extintor, içamento), o comunicado e a OS por função;
* **Cópia de um modelo da empresa**;
* **Importar do checklist:** traz as seções e os itens de um modelo da Auditoria. Os tipos que as ordens não usam ficam de fora, e a tela mostra quais;
* **Do zero**.

<figure><img src="../../.gitbook/assets/os-modelos-01.png" alt="Modelos com o botão Copiar da Biblioteca GNRx marcado com 1 e Novo modelo com 2"><figcaption><p>1: copie um modelo da GNRx. 2: ou crie um novo.</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste o modelo de ordem

* **Geral:** nome, NR de referência e o **Prefixo do código** (ex.: OM-). Cada modelo tem a sua numeração. Ligue **Exige máquina**, **Exige bloqueio de energias (LOTO)** ou **Exige PT liberada**, se for o caso.
* **Etapas:** clique numa etapa do meio para ligar ou desligar. Sem as duas, a ordem conclui direto do rascunho.
* **Cabeçalho:** os dados de abertura (solicitante, tipo de serviço, falha).
* **Itens:** o mesmo construtor do checklist, com tabela e decisão final.
* **Equipe e decisão:** os papéis (nome, **Mínimo**, **Assina**, **Decide**), **Quem dá a decisão final** (papel da equipe, usuário com a permissão ou os dois) e **Assinatura em sequência**.
{% endstep %}

{% step %}
### Ajuste o documento

Em **Documento**, escolha o **Estilo** (Formulário ou Relatório), a **Página** e a **Densidade**. Arrume os blocos na ordem do papel: mostre, esconda, mude o título da faixa e a referência legal. Clique em **Formulário em branco** para ver o PDF em branco, que também serve para imprimir e preencher à mão.

<figure><img src="../../.gitbook/assets/os-modelo-documento-01.png" alt="Bloco Documento do modelo com Estilo, Página e Densidade marcados com 1, as setas dos blocos com 2 e Formulário em PDF com 3"><figcaption><p>1: estilo, página e densidade. 2: a ordem dos blocos. 3: veja o PDF.</p></figcaption></figure>
{% endstep %}

{% step %}
### Salve

Salve. As ordens já abertas não mudam: cada uma guarda o modelo e o layout do PDF de quando foi criada. A OS por função e o comunicado guardam o layout de quando foram emitidos; o rascunho da OS segue o modelo até a emissão.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Com máquina, inclua o item de decisão final: é ele que bloqueia ou libera." | Inclua um item de decisão. |
| "Ao menos um papel com mínimo 1." | Ponha mínimo 1 em algum papel. |
| "Marque o papel que decide, ou deixe decidir por permissão." | Marque **Decide** num papel ou mude **Quem dá a decisão final**. |
| "No máximo um item de decisão final." | Deixe só uma decisão. |

## Dúvidas comuns

<details>

<summary>Como ligo a OS por função aos cargos e GHEs?</summary>

No modelo de OS por função, em **Cargos e GHEs**, escolha os cargos e os GHEs e clique em **Salvar vínculos**. Na emissão vale o modelo escolhido no rascunho, depois o do GHE, o do cargo e o modelo padrão da configuração.

</details>

<details>

<summary>Posso editar um modelo da GNRx?</summary>

Não. Clique em **Copiar para a empresa** e ajuste a cópia.

</details>
