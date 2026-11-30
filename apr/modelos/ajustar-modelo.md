---
description: "Copie um modelo de APR ou PT da GNRx e ajuste os itens do checklist."
icon: clipboard-list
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

# Ajustar um modelo de APR ou PT

**Para que serve:** definir o checklist de cada atividade e dizer quais respostas impedem a liberação.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar e editar os modelos de APR e PT da empresa.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Copie o modelo

No módulo APR, clique em **APR › Modelos de APR**. No módulo Permissão de Trabalho, clique em **Permissões de Trabalho › Modelos de PT**. Você só vê os modelos dos módulos que a empresa contratou. Os modelos da GNRx não mudam: clique em **Copiar para a empresa**. Para um modelo do zero, clique em **Novo modelo**.

<figure><img src="../.gitbook/assets/ts-modelos-01.png" alt="Lista de modelos com Copiar para a empresa e Já copiado: abrir cópia"><figcaption><p>Modelos</p></figcaption></figure>
{% endstep %}

{% step %}
### Informe as normas

Em normas, digite a norma e tecle Enter. Só o número já vira a NR (35 vira NR-35). A NR da atividade aparece como sugestão.
{% endstep %}

{% step %}
### Inclua e ajuste os itens

Clique em **Item nesta seção** ou em **Adicionar item**, no fim. Na janela **Novo item**, escolha o **Tipo** entre os 11 do checklist: conformidade, informação, texto, texto longo, número, data, hora, data e hora, única opção, múltiplas opções e imagem. Marque **Obrigatório** se precisar. Clique em **Incluir item**.

Para mudar um item, use os ícones da linha: Editar, Subir, Descer e Excluir. Ao editar, a janela é **Editar item ...** e o botão é **Aplicar**.
{% endstep %}

{% step %}
### Marque o que impede

Ligue **Impede a liberação** nas respostas que barram o trabalho:

* em conformidade, "Não conforme";
* em número, o valor fora da faixa (ex.: tensão acima de 0 V, com **Aceitável até** 0);
* em escolha, as opções marcadas (ex.: Chuva, Ventos fortes).

<figure><img src="../.gitbook/assets/ts-modelos-02.png" alt="Item de única opção com Chuva e Ventos fortes marcadas como impeditivas"><figcaption><p>Impede a liberação</p></figcaption></figure>
{% endstep %}

{% step %}
### Salve

Clique em **Salvar**.
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "marque ao menos uma opção que impede" | Marque a caixa da opção que barra o trabalho. |
| "informe a faixa aceitável" | Preencha **Aceitável de** ou **Aceitável até**. |
| "opção repetida" | Tire a opção duplicada. |

## Dúvidas comuns

<details>

<summary>Mudar o modelo muda a PT já aberta?</summary>

Não. A PT guarda uma cópia do checklist do momento em que foi criada.

</details>

<details>

<summary>Como peço foto de um item?</summary>

Use o tipo imagem. Cada item aceita até 10 fotos.

</details>
