---
description: "Crie a Permissão de Trabalho, responda o checklist e registre as fotos."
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

# Emitir uma PT

**Para que serve:** criar a Permissão de Trabalho de uma atividade e preencher o checklist no local.

{% hint style="info" %}
**Quem pode fazer:** Supervisor, Gestor ou Administrador, com a permissão de emitir Permissões de Trabalho e montar a equipe.
{% endhint %}

## Antes de começar

* Tenha um [modelo de PT](../modelos/ajustar-modelo.md).
* Com a APR liberada, tenha a APR aprovada, se a empresa exigir. Veja [APR e PT juntas](../integracao/apr-e-pt-juntas.md).

## Passo a passo

{% stepper %}
{% step %}
### Crie a permissão

Clique em **Permissões de Trabalho › Nova permissão**. Escolha a atividade, o modelo e a unidade. Com a APR liberada, escolha também a **APR da atividade**. Informe o **Início** e a **Validade (horas)**. Clique em **Criar permissão**.

<figure><img src="../../.gitbook/assets/pt-emitir-01.png" alt="Nova permissão de trabalho com a Atividade e o Modelo marcados com 1, a APR da atividade com 2, o Início e a Validade com 3 e Criar permissão com 4"><figcaption><p>1: atividade e modelo. 2: a APR. 3: início e validade. 4: crie.</p></figcaption></figure>
{% endstep %}

{% step %}
### Responda o checklist

Em **Checklist do modelo**, responda cada item. A resposta que bloqueia aparece em vermelho, com "...: impede a liberação". Nos itens de imagem, envie as fotos (JPEG, PNG ou WebP, até 10 MB).

<figure><img src="../../.gitbook/assets/pt-emitir-02.png" alt="Checklist da PT com o item Não conforme marcado com 1 e o aviso em Para liberar com 2"><figcaption><p>1: a resposta que impede. 2: o aviso em Para liberar.</p></figcaption></figure>
{% endstep %}

{% step %}
### Salve e monte a equipe

Clique em **Salvar alterações**. Depois, [monte a equipe](montar-equipe.md) e envie para liberação.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "O início não pode estar no passado." | Escolha o horário de agora em diante. |
| "Cada foto pode ter até 10 MB." | Diminua a foto e envie de novo. |
| "Até 10 fotos por item." | Apague uma foto antes de enviar outra. |

## Dúvidas comuns

<details>

<summary>A PT pode ser ligada a uma máquina ou ordem?</summary>

Sim, com as Ordens de SST. A PT ligada mostra a **Máquina** e a **Ordem**, com o link para cada uma. Quando o modelo de ordem exige PT, a ordem só entra em execução com a PT liberada.

</details>

<details>

<summary>Como sai o PDF?</summary>

No formulário do modelo, com caixas e assinaturas, como nas Ordens de SST. O Word sai no formato de relatório.

</details>

<details>

<summary>E o espaço confinado?</summary>

Escolha a atividade de espaço confinado: a permissão vira a PET da NR-33. Veja [Emitir uma PET](emitir-pet.md).

</details>

<details>

<summary>Sem validade, quanto vale a PT?</summary>

A validade padrão da empresa, em [Bloqueio e validade](../configuracoes/bloqueio-e-validade.md).

</details>
