---
description: "Traga para a GNRx a CIPA que já foi eleita fora da plataforma, com os membros e a estabilidade dos eleitos."
icon: file-import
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

# Importar o mandato vigente

**Para que serve:** começar a usar a GNRx com a CIPA que já está em mandato. Você preenche uma planilha com os membros e cada unidade ganha o mandato vigente, sem refazer a eleição.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de gerenciar mandatos da CIPA.
{% endhint %}

## Antes de começar

* Os membros precisam estar [cadastrados como colaboradores](../estruturas/colaboradores/criar-colaborador.md), com o CPF.
* A unidade não pode ter mandato vigente na GNRx. O modelo só lista as unidades sem mandato.
* Tenha em mãos o início e o fim do mandato, a representação (empregador ou empregados) e a condição (titular ou suplente) de cada membro.

## Passo a passo

{% stepper %}
{% step %}
### Abra a importação

Em **Mandatos**, clique em **Importar mandato vigente**.

<figure><img src="../.gitbook/assets/cipa-importar-mandato-01.png" alt="Tela Mandatos e reuniões com o botão Importar mandato vigente em destaque"><figcaption><p>Mandatos e reuniões</p></figcaption></figure>
{% endstep %}

{% step %}
### Baixe o modelo e preencha

Clique em **Baixar modelo** (1). Preencha um membro por linha: CPF, unidade, início e fim do mandato, representação e condição. Se o fim ficar em branco, ele é 1 ano depois do início. Cabem até 2.000 linhas.

Depois arraste a planilha para a área indicada (2) ou clique nela para escolher o arquivo. Ela precisa estar em .xlsx e ter até 10 MB.

<figure><img src="../.gitbook/assets/cipa-importar-mandato-02.png" alt="Janela Importar mandato vigente da CIPA com o botão Baixar modelo e a área de envio numerados"><figcaption><p>Modelo e envio da planilha</p></figcaption></figure>
{% endstep %}

{% step %}
### Confira a prévia

A GNRx lê a planilha e não grava nada ainda. A tabela (1) mostra quantas linhas entram como novas, quantas já existem e quantas ficam de fora. Os avisos (2) dizem a linha e o motivo de cada uma que ficou de fora.

Se algo estiver errado, corrija a planilha e clique em **Trocar planilha**. Se estiver certo, clique em **Continuar**.

<figure><img src="../.gitbook/assets/cipa-importar-mandato-03.png" alt="Prévia da importação com a tabela de membros e a lista de avisos numeradas"><figcaption><p>Prévia</p></figcaption></figure>
{% endstep %}

{% step %}
### Confirme

A tela resume o que vai acontecer:

* as linhas de cada unidade viram o mandato vigente dela, sem eleição nem ata de posse;
* os eleitos ganham a estabilidade, da inscrição até 1 ano depois do fim do mandato;
* unidade que já tem mandato vigente fica de fora.

Confirme para gravar.
{% endstep %}

{% step %}
### Veja o relatório e gere as reuniões

O relatório mostra o que entrou. O mandato entra sem o calendário de reuniões. Clique em **Abrir o mandato** para gerá-lo ([conduzir as reuniões](agendar-reuniao.md)). Se entrou mais de um mandato, o botão é **Ver os mandatos vigentes**.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Importar de novo é seguro: a unidade que já ganhou o mandato fica de fora e nada se duplica.
{% endhint %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Envie a planilha no formato .xlsx, a do modelo." | Salve o arquivo em .xlsx, de preferência no próprio modelo. |
| "A planilha passou de 10 MB." | Divida a planilha em partes e importe uma de cada vez. |
| "Mandato encerrado em …: a carga é só do mandato em vigor." | Essa linha é de um mandato que já acabou. Tire-a da planilha. |
| "Nada novo para gravar nesta planilha." | Tudo o que está na planilha já existe ou ficou de fora. Confira os avisos. |
| "Não foi possível ler a planilha agora. Tente de novo em instantes." | Espere um pouco e envie de novo. |

## Dúvidas comuns

<details>

<summary>Preciso cadastrar a eleição que já aconteceu?</summary>

Não. O mandato entra direto, sem eleição nem ata de posse. A próxima eleição da unidade você abre normalmente na GNRx.

</details>

<details>

<summary>Como fica a estabilidade dos eleitos?</summary>

Ela é criada sozinha para os representantes dos empregados e aparece em [Acompanhar a estabilidade da CIPA](../estabilidade/acompanhar-estabilidade.md).

</details>
