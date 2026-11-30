---
description: "Cadastre os exames, os médicos e o coordenador do PCMSO da saúde ocupacional."
icon: stethoscope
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

# Cadastrar exames e médicos

**Para que serve:** preparar a saúde ocupacional: os exames que a empresa usa, os médicos examinadores e o coordenador do PCMSO.

{% hint style="info" %}
**Quem pode fazer:** Gestor ou Administrador, com a permissão de cadastrar exames, médicos, a matriz de exames por GHE e a configuração da saúde ocupacional.
{% endhint %}

## Passo a passo

{% stepper %}
{% step %}
### Confira os exames

No eSocial SST, abra os exames da saúde ocupacional. A GNRx já traz 20 exames comuns, como exame clínico, audiometria, espirometria e hemograma, cada um com o código da Tabela 27 do eSocial.

<figure><img src="../.gitbook/assets/esst-saude-exames-01.png" alt="Lista de exames com o código da Tabela 27"><figcaption><p>Exames</p></figcaption></figure>
{% endstep %}

{% step %}
### Cadastre os exames que faltam

Para um exame que não está na lista, busque o procedimento na Tabela 27 por código ou nome, dê o nome e salve.
{% endstep %}

{% step %}
### Cadastre os médicos

Cadastre cada médico com o nome, o CRM e a UF (o CPF é opcional).
{% endstep %}

{% step %}
### Escolha o coordenador e o aviso

Na configuração da saúde, escolha o coordenador do PCMSO e com quantos dias de antecedência avisar o vencimento dos exames (de 1 a 180; o padrão é 30). Salve. Aparece "Configuração da saúde ocupacional salva".
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe o código do procedimento da Tabela 27 (4 dígitos)." | Escolha o procedimento na busca. |
| "Informe o número do CRM (até 10 caracteres)." | Confira o CRM. |
| "CPF do médico inválido." | Corrija o CPF ou deixe em branco. |

## Dúvidas comuns

<details>

<summary>Posso mudar um exame da GNRx?</summary>

Não. Os exames da GNRx são só para leitura. Cadastre um da empresa, se precisar.

</details>
