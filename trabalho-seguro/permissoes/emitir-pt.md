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

* Tenha um [modelo de PT](../configuracoes/ajustar-modelo.md) e, se exigida, a [APR aprovada](../apr/fazer-apr.md).

## Passo a passo

{% stepper %}
{% step %}
### Crie a permissão

Clique em **Permissões de Trabalho › Nova permissão**. Escolha a atividade, o modelo, a **APR da atividade** e a unidade. Informe o **Início** e a **Validade (horas)**. Clique em **Criar permissão**.

<figure><img src="../.gitbook/assets/ts-pt-01.png" alt="Nova permissão de trabalho preenchida e ligada à APR"><figcaption><p>Nova permissão</p></figcaption></figure>
{% endstep %}

{% step %}
### Responda o checklist

Em **Checklist do modelo**, responda cada item. A resposta que bloqueia aparece em vermelho, com "...: impede a liberação". Nos itens de imagem, envie as fotos (JPEG, PNG ou WebP, até 10 MB).

<figure><img src="../.gitbook/assets/ts-pt-02.png" alt="Checklist da PT com um item que impede a liberação e um item com foto"><figcaption><p>Checklist</p></figcaption></figure>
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

<summary>E o espaço confinado?</summary>

Escolha a atividade de espaço confinado: a permissão vira a PET da NR-33. Veja [Emitir uma PET](emitir-pet.md).

</details>

<details>

<summary>Sem validade, quanto vale a PT?</summary>

A validade padrão da empresa, em [Bloqueio e validade](../configuracoes/bloqueio-e-validade.md).

</details>
