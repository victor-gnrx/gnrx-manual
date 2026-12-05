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

Na APR, clique em **APR › Modelos de APR**. Na Permissão de Trabalho, clique em **Permissões de Trabalho › Modelos de PT**. Você só vê os modelos dos módulos que a empresa contratou. Os modelos da GNRx não mudam: clique em **Novo modelo**, em **A partir de um modelo da GNRx** e em **Usar este** (ou em **Já copiado: abrir**, se a cópia já existe). Em **Novo modelo** há também **Cópia de um modelo da empresa** e **Do zero**.

<figure><img src="../../.gitbook/assets/ts-modelos-01.png" alt="Janela Escolha o modelo da GNRx com Usar este e Já copiado: abrir em destaque"><figcaption><p>Modelos da GNRx</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste o geral e o fluxo

Em **Geral**, informe o **Nome**, a **Descrição** e as **Normas** (digite e tecle Enter; só o número vira a NR). Em **Prefixo do código**, ponha o início do código (ex.: PT-ALT-): cada modelo tem a sua numeração; em branco, vale a numeração da empresa.

Em **Fluxo**:

* **Aprovação por usuário** (APR): desligada, a APR fecha quando todos assinam;
* **Etapa de liberação** (PT): desligada, quem tem a permissão libera direto do rascunho;
* **Assinatura em sequência:** cada papel assina depois dos que vêm antes;
* **Exige medição da atmosfera** (PT);
* **Exige APR aprovada** (PT): a PT só sai do rascunho ligada a uma APR aprovada. Em **De quais modelos de APR**, escolha os modelos ou deixe **Qualquer modelo de APR**.
{% endstep %}

{% step %}
### Monte o cabeçalho e a equipe

Em **Cabeçalho**, inclua os campos de abertura (texto, número, data, hora, opção ou colaborador). Os obrigatórios são cobrados ao enviar a PT ou aprovar a APR.

Em **Equipe**, monte os papéis: nome, mínimo, se assina e se libera (ou aprova) dentro da equipe. A PET já vem com supervisor de entrada e vigia, que a NR-33 exige.

Em **O que cada papel precisa ter**, escolha os treinamentos e os EPIs de cada papel. Eles se somam aos treinamentos exigidos pela atividade. O EPI precisa estar entregue, ativo e dentro do prazo de troca.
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

<figure><img src="../../.gitbook/assets/ts-modelos-02.png" alt="Janela Editar item com as opções Chuva, Ventos fortes e Descargas atmosféricas marcadas e a chave Impede a liberação em destaque"><figcaption><p>Opções que impedem a liberação</p></figcaption></figure>
{% endstep %}

{% step %}
### Ajuste o documento e salve

Em **Documento**, arrume os blocos do PDF, como nas Ordens de SST: estilo formulário ou relatório, blocos visíveis e a ordem. Clique em **Formulário em branco** para ver o PDF em branco, que também serve para imprimir. Clique em **Salvar**. Os documentos já abertos não mudam.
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
