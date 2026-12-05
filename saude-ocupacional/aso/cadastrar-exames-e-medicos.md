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

Na Saúde Ocupacional, clique em **Configurações › Exames**. Em **Da GNRx** estão os 20 exames comuns, como exame clínico, audiometria, espirometria e hemograma, cada um com o código da Tabela 27 do eSocial.

<figure><img src="../.gitbook/assets/saude-exames-01.png" alt="Tela Exames com as seções Da empresa e Da GNRx e o botão Novo exame em destaque"><figcaption><p>Exames da empresa e da GNRx</p></figcaption></figure>
{% endstep %}

{% step %}
### Cadastre os exames que faltam

Clique em **Novo exame**. Informe o **Código da Tabela 27** e o **Nome na empresa**, deixe **Ativo** marcado e salve. O exame aparece em **Da empresa**.
{% endstep %}

{% step %}
### Cadastre os médicos

Clique em **Estruturas › Médicos** e depois em **Novo médico**. Informe **Nome**, **CRM** e **UF**. O **CPF** é opcional.
{% endstep %}

{% step %}
### Escolha o coordenador e o aviso

Clique em **Configurações › Configuração da saúde**. Em **PCMSO e vencimentos**, escolha o **Coordenador do PCMSO** e os **Dias de aviso** do vencimento dos exames (de 1 a 180; o padrão é 30). Salve. Aparece "Configuração da saúde ocupacional salva".
{% endstep %}
{% endstepper %}

## Deu errado?

| Mensagem na tela | O que fazer |
| --- | --- |
| "Informe o código do procedimento da Tabela 27 (4 dígitos)." | Confira o código. |
| "Informe o número do CRM (até 10 caracteres)." | Confira o CRM. |
| "CPF do médico inválido." | Corrija o CPF ou deixe em branco. |

## Dúvidas comuns

<details>

<summary>E se o exame do ASO tiver pendência?</summary>

Na **Configuração da saúde**, escolha se o ASO com pendência nos exames (data, ordem da audiometria, observação) **avisa** (o padrão: conclui, mas o S-2220 dele fica recusado até corrigir) ou **bloqueia** a conclusão. O resultado, o médico e a data travam sempre.

</details>

<details>

<summary>Posso mudar um exame da GNRx?</summary>

Não. Os exames da GNRx são só para leitura. Cadastre um da empresa, se precisar.

</details>
