---
description: "Emita o ASO do colaborador com os riscos e os exames da matriz, conclua e baixe."
icon: file-medical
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

# Emitir um ASO

**Para que serve:** emitir o Atestado de Saúde Ocupacional (ASO) de um colaborador, com os riscos do GHE e os exames da matriz, e baixar em PDF ou Word, com o conteúdo da NR-7.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de emitir, importar, concluir e cancelar ASOs.
{% endhint %}

## Antes de começar

* [Monte a matriz de exames](montar-matriz-exames.md) do GHE do colaborador.

## Passo a passo

{% stepper %}
{% step %}
### Crie o ASO

Na saúde ocupacional, crie um ASO. Escolha o colaborador e o tipo: admissional, periódico, retorno ao trabalho, mudança de risco, monitoração pontual ou demissional. A GNRx já traz os riscos do GHE, o coordenador do PCMSO e os exames da matriz para o tipo.

<figure><img src="../.gitbook/assets/esst-saude-aso-01.png" alt="ASO em rascunho com os riscos e os exames da matriz"><figcaption><p>ASO em rascunho</p></figcaption></figure>
{% endstep %}

{% step %}
### Registre os exames

Informe a data e o resultado de cada exame (normal, alterado, estável ou agravamento). Na audiometria, diga se é referencial ou sequencial. Nos exames "outros", descreva o procedimento na observação.
{% endstep %}

{% step %}
### Registre o resultado

Escolha o médico que fez o exame clínico e o resultado: apto ou inapto.
{% endstep %}

{% step %}
### Conclua e baixe

Confira o que falta, se a tela mostrar, e conclua. Depois, baixe o ASO em PDF ou Word. Veja também [Enviar o S-2220](enviar-s2220.md).
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe se o trabalhador está apto ou inapto." | Escolha o resultado. |
| "Informe o médico que realizou o exame clínico (nome, CRM e UF)." | Escolha ou informe o médico. |
| "Audiometria: informe se é referencial ou sequencial." | Escolha a ordem da audiometria. |
| "Exame ...: descreva o procedimento na observação." | Escreva a observação do exame "outros". |
| "Exame ...: a data do exame não pode ser depois da data do ASO." | Corrija a data. |
| "Informe ao menos um exame realizado (o exame clínico conta)." | Inclua pelo menos o exame clínico. |

## Dúvidas comuns

<details>

<summary>O GHE não tem riscos.</summary>

O ASO sai com "Ausência de riscos ocupacionais específicos.".

</details>

<details>

<summary>Errei um ASO concluído.</summary>

Cancele e refaça, enquanto ele não foi aceito pelo eSocial nem tem recibo informado.

</details>
