---
description: "Elabore o PCMSO da unidade, conclua e revise quando precisar."
icon: file-shield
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

# Elaborar o PCMSO

**Para que serve:** montar o Programa de Controle Médico de Saúde Ocupacional (PCMSO) de cada unidade (NR-7, item 7.5), com os GHEs, os riscos, os exames da matriz e os textos da norma, e emitir o documento.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar, emitir e substituir o PCMSO e o relatório analítico.
{% endhint %}

## Antes de começar

* Cadastre os [GHEs](../estruturas/ghes/criar-ghe.md) da unidade e [monte a matriz de exames](../aso/montar-matriz-exames.md).
* Cadastre o médico responsável em [Cadastrar exames e médicos](../aso/cadastrar-exames-e-medicos.md).

## Passo a passo

{% stepper %}
{% step %}
### Crie o rascunho

Clique em **PCMSO › PCMSO** e crie o PCMSO da unidade. Ele nasce em rascunho, com número, e traz ao vivo os GHEs, as funções, os riscos e os exames da matriz.

<figure><img src="../.gitbook/assets/saude-pcmso-01.png" alt="PCMSO em rascunho com Falta para concluir, Vale conferir, o Médico responsável marcado com 1 e Concluir com 2"><figcaption><p>1: escolha o médico. 2: conclua.</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha

Em **Identificação**, escolha o **Médico responsável** e a vigência (sem o fim, vale um ano). Os textos da NR-7 já vêm prontos; troque os que este PCMSO precisa mudar.
{% endstep %}

{% step %}
### Conclua e baixe

Confira **Falta para concluir** e **Vale conferir** e clique em **Concluir**. O PCMSO passa a vigente, e o anterior da unidade fica substituído. Clique em **Baixar PDF** ou **Baixar Word**, com a assinatura eletrônica do médico e o código de autenticidade.
{% endstep %}
{% endstepper %}

## Deu errado?

| Pendência | O que fazer |
| --- | --- |
| Sem médico responsável | Escolha o médico. |
| Fim da vigência antes do início | Corrija as datas. |
| Unidade sem GHE ativo | Cadastre os GHEs da unidade. |

## Dúvidas comuns

<details>

<summary>GHE sem exames trava a conclusão?</summary>

Não. GHE sem exames, matriz sem o exame clínico, risco sem possíveis agravos e GHE sem colaboradores só geram aviso.

</details>

<details>

<summary>Como reviso o PCMSO?</summary>

No vigente, clique em **Revisar**. Ela cria a versão seguinte em rascunho, com os textos e o médico copiados. Ao concluir, a anterior fica substituída. Cada unidade tem no máximo um rascunho e um vigente.

</details>

<details>

<summary>Desisti de um rascunho.</summary>

Apague pela lixeira, que só aparece no rascunho, e confirme em **Apagar o rascunho?** com **Apagar**. O PCMSO vigente, se houver, continua valendo.

</details>

<details>

<summary>Como mudo os textos para todos os PCMSOs?</summary>

Clique em **PCMSO › Textos padrão do PCMSO**. Cada texto mostra o selo de origem; para voltar ao texto da norma, use **Voltar ao padrão**. São as 10 seções da NR-7 (objetivo, diretrizes, vigilância, responsabilidades, exames, critérios e condutas, ASO, prontuário, relatório analítico). Vazio volta ao texto da norma. Vale o mais específico: o do PCMSO, depois o da empresa, depois o da NR-7.

</details>
