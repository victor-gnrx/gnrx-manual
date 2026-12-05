---
description: "Cadastre e publique o questionário que a empresa usa na pesquisa psicossocial."
icon: list-ol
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

# Cadastrar um questionário

**Para que serve:** cadastrar o questionário que a empresa usa (por exemplo, o licenciado pela consultoria), ligar cada dimensão aos fatores do Guia do MTE e publicar.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar e publicar os questionários da empresa.
{% endhint %}

## Antes de começar

* Tenha o texto do questionário, as escalas de resposta e, se for validado, a fonte do estudo de validação da versão brasileira.
* Confira se a licença permite usar o questionário.

## Passo a passo

{% stepper %}
{% step %}
### Crie o questionário

No módulo Psicossocial, abra os questionários e clique em **Novo questionário**. Dê o nome e, se quiser, a sigla, a descrição, a fonte e a licença. Marque **Questionário validado no Brasil** só se tiver o estudo de validação.

<figure><img src="../.gitbook/assets/psico-questionario-01.png" alt="Questionário HSE-IT do catálogo com as abas marcadas com 1, as dimensões com 2 e Ajustes do cálculo com 3"><figcaption><p>1: Perguntas, Escalas de resposta e Sobre o questionário. 2: as dimensões. 3: como a nota da dimensão é calculada.</p></figcaption></figure>
{% endstep %}

{% step %}
### Monte as escalas

Cadastre as escalas de resposta (ex.: de "Nunca" a "Sempre"), com 2 a 11 opções cada.
{% endstep %}

{% step %}
### Monte as dimensões e os itens

Para cada dimensão (ex.: Demandas no trabalho), abra **Ajustes do cálculo**: em **Quando a nota da dimensão é alta**, escolha **É ruim** ou **É bom** e ajuste **Favorável até** e **Desfavorável desde**. Marque os **Fatores do Guia do MTE**. Inclua as perguntas. Na pergunta escrita no sentido contrário ao da dimensão, clique em **Inverter**: o botão passa a mostrar **Invertida**. Clique em **Salvar rascunho**.

Se o questionário já está pronto num arquivo, use **Colar JSON**. O formato está em **Colar o conteúdo pronto**, mais abaixo.
{% endstep %}

{% step %}
### Publique

Clique em **Publicar versão** (com o número da versão). Só a versão publicada pode ir para uma campanha.
{% endstep %}
{% endstepper %}

## Colar o conteúdo pronto

**Colar JSON** troca as escalas e as dimensões da tela pelo texto colado. Nada é gravado até você clicar em **Salvar rascunho**. O texto segue este formato:

```json
{
  "escalas": [
    { "chave": "freq5", "opcoes": [
      { "valor": 0, "rotulo": "Nunca" },
      { "valor": 1, "rotulo": "Raramente" },
      { "valor": 2, "rotulo": "Às vezes" },
      { "valor": 3, "rotulo": "Frequentemente" },
      { "valor": 4, "rotulo": "Sempre" }
    ] }
  ],
  "dimensoes": [
    {
      "chave": "demandas",
      "nome": "Demandas no trabalho",
      "sentido": "maior_pior",
      "faixas": { "favoravel_ate": 33.3, "desfavoravel_desde": 66.7 },
      "fatores": ["Excesso de demandas no trabalho (sobrecarga)"],
      "itens": [
        { "codigo": "D1", "texto": "Seu trabalho acumula?", "escala": "freq5", "invertido": false }
      ]
    }
  ]
}
```

* **escalas:** as opções de resposta. O menor valor vira 0 e o maior vira 100.
* **sentido:** `maior_pior` (nota alta é ruim, ex.: demandas) ou `maior_melhor` (nota alta é boa, ex.: apoio da chefia).
* **faixas:** onde termina o favorável e começa o desfavorável, de 0 a 100.
* **fatores:** os fatores do Guia que a dimensão mede, pelo nome, igual à lista **Fatores do Guia do MTE** do editor. Acento e maiúscula não fazem diferença. O nome que não bater fica de fora: marque na tela depois de colar.
* **itens:** as perguntas. `escala` é a `chave` de uma escala; `invertido` vale `true` na pergunta escrita ao contrário.

Limites: de 1 a 10 escalas, de 1 a 40 dimensões e até 200 perguntas.

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Para marcar como validado, informe a fonte (o estudo de validação da versão brasileira)." | Informe a fonte ou desmarque validado. |
| "Publique o questionário antes de usar numa campanha." | Publique o rascunho. |
| "Não há rascunho para publicar." | Faça uma mudança no conteúdo antes de publicar. |
| "O texto não é um JSON com escalas e dimensoes." | Confira o texto colado com o formato acima. |
| "Fatores não encontrados, que ficam de fora: .... Marque na tela depois de colar." | Corrija o nome no texto ou marque o fator na tela. |

## Dúvidas comuns

<details>

<summary>Preciso cadastrar um questionário?</summary>

Não necessariamente. O catálogo já traz o **HSE-IT** publicado, com a fonte e a licença. Escolha-o direto na campanha.

</details>

<details>

<summary>Posso mudar o questionário publicado?</summary>

A versão publicada não muda. Ao editar, o GNRx cria a próxima versão em rascunho. As campanhas já feitas continuam com a versão delas.

</details>

<details>

<summary>Por que ligar a dimensão aos fatores?</summary>

Para o resultado sair na linguagem do MTE: cada dimensão aponta os fatores do Guia que ela mede.

</details>
