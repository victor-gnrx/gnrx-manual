---
description: "O caminho completo de uma Permissão de Trabalho, da emissão ao encerramento."
icon: route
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

# Emitir e liberar uma PT do começo ao fim

**Para que serve:** mostrar, na ordem, tudo o que acontece com uma Permissão de Trabalho: da APR ao encerramento.

{% hint style="info" %}
**Quem pode fazer:** quem emite é Supervisor, Gestor ou Administrador, com a permissão de emitir Permissões de Trabalho e montar a equipe. Quem libera é Gestor ou Administrador, com a permissão de liberar, revalidar, encerrar e cancelar Permissões de Trabalho.
{% endhint %}

## Antes de começar

* Tenha um [modelo de PT](../modelos/ajustar-modelo.md) para a atividade. A GNRx já traz modelos por NR.
* Confira os [treinamentos exigidos](../configuracoes/treinamentos-exigidos.md) e o [bloqueio e a validade](../configuracoes/bloqueio-e-validade.md).

## Passo a passo

{% stepper %}
{% step %}
### Aprove a APR, se a empresa tiver a APR

Com a APR liberada, a PT se liga a uma APR aprovada da mesma unidade. Na APR aprovada, clique em **Emitir PT desta APR**. Veja [APR e PT juntas](../integracao/apr-e-pt-juntas.md).

<figure><img src="../../.gitbook/assets/pt-apr-aprovada-01.png" alt="APR aprovada com o botão Emitir PT desta APR"><figcaption><p>APR aprovada</p></figcaption></figure>
{% endstep %}

{% step %}
### Crie a PT

Em **Permissões de Trabalho › Nova permissão**, escolha a atividade, o modelo, a APR (com a APR liberada), a unidade, o início e a validade. Veja [Emitir uma PT](../permissoes/emitir-pt.md).

<figure><img src="../../.gitbook/assets/pt-emitir-01.png" alt="Nova permissão de trabalho preenchida e ligada à APR"><figcaption><p>Nova permissão</p></figcaption></figure>
{% endstep %}

{% step %}
### Preencha o checklist e monte a equipe

Responda os itens e tire as fotos pedidas. Inclua a equipe: o GNRx confere treinamentos e documentos de cada pessoa. Todos assinam. Na PET, registre a medição da atmosfera e inclua o vigia e o supervisor de entrada. Veja [Montar a equipe](../permissoes/montar-equipe.md).

<figure><img src="../../.gitbook/assets/pt-emitir-02.png" alt="Checklist da PT com um item que impede a liberação e um item com foto"><figcaption><p>Checklist</p></figcaption></figure>
{% endstep %}

{% step %}
### Envie para liberação

Clique em **Enviar para liberação**. Se algo faltar, o quadro **Para enviar à liberação:** mostra o quê.
{% endstep %}

{% step %}
### Libere

Quem libera abre a PT e clica em **Liberar**. O GNRx confere tudo de novo na hora. Veja [Liberar ou devolver uma PT](../permissoes/liberar-pt.md).

<figure><img src="../../.gitbook/assets/pt-liberar-02.png" alt="Permissão liberada com a data e hora de validade"><figcaption><p>PT liberada</p></figcaption></figure>
{% endstep %}

{% step %}
### Imprima e acompanhe

Clique em **Baixar PDF** e deixe a PT no local. Pelo QR, qualquer um confere se ela vale. No fim, revalide ou encerre. Veja [Revalidar ou encerrar](../permissoes/revalidar-encerrar.md).

<figure><img src="../../.gitbook/assets/pt-qr-01.png" alt="Página pública do QR com a faixa verde Vale agora até"><figcaption><p>Conferência pelo QR</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Dúvidas comuns

<details>

<summary>A PT precisa de APR?</summary>

Só se a empresa tem a APR e ligou **Exigir APR aprovada** em [Bloqueio e validade](../configuracoes/bloqueio-e-validade.md).

</details>

<details>

<summary>A PT vence sozinha?</summary>

Ela deixa de valer no fim da validade, e o QR mostra isso. Mas o encerramento é sempre de uma pessoa: o GNRx destaca a PT vencida e aberta.

</details>
