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

No GRO, abra o LTCAT, escolha a unidade e gere o rascunho. Cada linha é um GHE com um agente da Tabela 24 do eSocial, com a medição, a exposição e as medidas do inventário.

<figure><img src="../.gitbook/assets/gro-ltcat-01.png" alt="LTCAT em rascunho com as linhas agrupadas por GHE"><figcaption><p>LTCAT em rascunho</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha o cabeçalho

Informe o profissional (engenheiro de segurança do trabalho ou médico do trabalho), o nome, o registro, a data da avaliação, o objetivo e a metodologia.
{% endstep %}

{% step %}
### Confira a conclusão de cada linha

A GNRx sugere se a linha enseja aposentadoria especial e o tempo (15, 20 ou 25 anos). As linhas marcadas para conferir pedem a sua decisão. Abra a linha, ajuste a exposição, a eficácia de EPC e EPI e a fundamentação, e salve. Salvar confirma a conclusão.

<figure><img src="../.gitbook/assets/gro-ltcat-02.png" alt="Linha do LTCAT com a medição, a exposição e a conclusão"><figcaption><p>Conclusão da linha</p></figcaption></figure>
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
