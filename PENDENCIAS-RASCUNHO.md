# Pendências do rascunho dos módulos de SST

Branch `rascunho/gro-trabalho-seguro-estudio`. Módulos: GRO / PGR, Trabalho Seguro, Estúdio de Documentos, Psicossocial, eSocial SST, Saúde Ocupacional e Ergonomia.

Texto completo. Prints completos em Saúde Ocupacional, Ergonomia e Trabalho Seguro. Apague este arquivo quando tudo abaixo estiver resolvido.

## Prints que faltam (13)

| Print | Página | Por que falta | Quem resolve |
| --- | --- | --- | --- |
| `psico-app-01`, `psico-app-02` | psicossocial/campanhas/responder-pelo-app.md | App do colaborador (Flutter) | Victor |
| `psico-app-equipe-01` | psicossocial/app/minha-equipe.md | App do colaborador | Victor |
| `psico-app-acoes-01` | psicossocial/app/minhas-acoes.md | App do colaborador | Victor |
| `psico-app-devolutiva-01` | psicossocial/app/ver-devolutiva.md | App do colaborador | Victor |
| `psico-clinica-01` | psicossocial/clinica/painel-da-clinica.md | Portal da clínica, com login | Victor |
| `estudio-galeria-02` | estudio-documentos/documentos/escolher-tema.md | Tema travado pela clínica, portal da clínica | Victor |
| `estudio-clientes-01` | estudio-documentos/documentos/tema-por-cliente.md | Portal da clínica | Victor |
| `psico-ia-01` | psicossocial/avaliacoes/sugerir-analise-ia.md | A Norma deu erro na API local | Front, depois da correção da API |
| `psico-convites-01` | psicossocial/campanhas/enviar-convites.md | O envio sai de verdade por e-mail e WhatsApp | Victor (com contatos de teste) |
| `esst-cat-direta-01` | esocial-sst (CAT direta) | A empresa de teste usa a Gestão de Acidentes | Empresa de teste sem Acidentes |
| `gro-baixar-pgr-02` | gro (baixar o PGR) | Precisa de um PDF de PGR | Victor |
| `gro-publicar-02` | gro (publicar o inventário) | Janela "Inventário publicado"; publicar troca a versão vigente de Betim | Victor |

Fluxo: converter o .jpg de `prints-manual/` para PNG em `<módulo>/.gitbook/assets/` com o mesmo nome, recortar e anotar.

## Dados reais nos prints (o repositório e o manual são públicos)

- Logo da empresa de teste nas prévias de tema do Estúdio (`estudio-galeria-01`, `estudio-editor-01`). Nos PDFs do Psicossocial o cabeçalho foi cortado.
- Nome do certificado A1 em `estudio-assinatura-01` (o CNPJ foi coberto).
- Nome do usuário em "Criada por" em `psico-concluir-01` e em outras telas.

Decidir se ficam ou se o front refaz com dados fictícios.

## Para publicar

1. Renovar o token do GitBook MCP (`/mcp`).
2. Merge da branch na `main`.
3. Criar os 7 espaços com os slugs combinados com o front e importar cada pasta.
4. Incluir os 7 no grupo "Módulos" do `SUMMARY.md` raiz.

## Outras decisões em aberto

- CIPA e DDS publicados: mapa de risco com o nível do GRO e o botão "Pelos riscos do GRO".
- Alterações em `dds/` (sem commit).
- Páginas de importação de Treinamentos, Acidentes e CIPA: ir para a `main` antes ou junto. Só a da CIPA existe (sem commit, da sessão do front).
