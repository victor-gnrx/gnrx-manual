---
description: "Gere o rascunho do LTCAT da unidade a partir do inventário publicado e confira a conclusão de cada linha."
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

# Gerar o LTCAT

**Para que serve:** montar o Laudo Técnico das Condições Ambientais do Trabalho (LTCAT) da unidade, com uma linha por GHE e agente nocivo e a conclusão sobre a aposentadoria especial.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de elaborar, concluir e emitir o LTCAT.
{% endhint %}

## Antes de começar

* [Publique o inventário](../inventario/publicar-inventario.md) da unidade. O LTCAT sai dele.

## Passo a passo

{% stepper %}
{% step %}
### Gere o rascunho

Clique em **Gerenciamento de riscos › LTCAT e PPP** e depois em **Gerar LTCAT**. Escolha a **Unidade** e clique em **Gerar rascunho**. Em **Agentes por GHE**, cada GHE traz os agentes da Tabela 24 do eSocial, com a medição, a exposição e as medidas do inventário.

<figure><img src="../.gitbook/assets/gro-ltcat-01.png" alt="LTCAT em rascunho com a conclusão sugerida de um agente em destaque"><figcaption><p>LTCAT em rascunho</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha o cabeçalho

Em **Profissional e avaliação**, clique em **Editar**. Escolha a **Formação** (Engenheiro de segurança do trabalho ou Médico do trabalho) e informe **Nome do profissional**, **Registro no conselho**, **Data da avaliação**, **Objetivo**, **Metodologia**, **Conclusão geral** e **Observações**. Salve.
{% endstep %}

{% step %}
### Confira a conclusão de cada linha

Cada agente mostra a conclusão sugerida ("Aposentadoria especial · 25 anos" ou "Sem aposentadoria especial") e o grau. Os que têm o selo **Confira** pedem a sua decisão. Clique em **Conferir** (nas outras linhas, **Editar**). Ajuste **Exposição**, **EPC eficaz** e **EPI eficaz** e os outros campos. Em **Conclusão**, escolha **Dá aposentadoria especial** ou **Não dá aposentadoria especial**, o **Tempo para a aposentadoria** (o padrão é **Pelo Anexo IV**) e a **Fundamentação**. Clique em **Confirmar conclusão**.

<figure><img src="../.gitbook/assets/gro-ltcat-02.png" alt="Janela da linha do LTCAT com a Exposição marcada com 1, EPC e EPI eficaz com 2, a Conclusão com 3 e Confirmar conclusão com 4"><figcaption><p>1: a exposição. 2: EPC e EPI eficaz. 3: a conclusão. 4: confirme.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

Depois, [emita o LTCAT](emitir-ltcat.md).

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "O LTCAT sai do inventário de riscos publicado. Publique o inventário da unidade antes." | [Publique o inventário](../inventario/publicar-inventario.md). |
| "Só a exposição habitual e permanente enseja aposentadoria especial (Lei 8.213/1991, art. 57, §3º)." | Corrija a exposição ou marque que não enseja. |
| "Quando enseja aposentadoria especial, informe o tempo: 15, 20 ou 25 anos." | Escolha o tempo. |
| "A data da avaliação não pode ser futura." | Corrija a data. |

## Dúvidas comuns

<details>

<summary>Como a GNRx sugere a conclusão?</summary>

Exposição que não é habitual e permanente não enseja. Com medição e limite, acima do limite enseja e abaixo não. Sem medição, ou com EPI eficaz (fora o ruído), a sugestão vem marcada para você conferir.

</details>

<details>

<summary>De onde vem o tempo de aposentadoria?</summary>

Do Anexo IV do Decreto 3.048: 25 anos para a maioria dos agentes; 20 para o amianto e a mineração subterrânea afastada da frente; 15 para a mineração subterrânea na frente de produção.

</details>
