# Manual do V3REvent

Fonte do manual do usuário do V3REvent (`https://docs.v3revent.v3rtech.com.br`), no modelo Starlight da casa
(`v3rtech-infra/manuais/modelo-starlight`). Este repositório tem **só conteúdo e identidade**; o publicador do
servidor da V3RTECH monta o manual dentro do modelo e publica o `dist/`.

| Item | O que é |
|---|---|
| `conteudo/` | páginas em Markdown (o caminho é o endereço) |
| `produto.config.json` | nome, cores, papéis, temas, sinônimos de busca, suporte |
| `publico/` | imagens e logos, servidos em `/assets/…` |
| `redirecionamentos.json` | endereços antigos → novos (vazio: todos os endereços foram mantidos) |
| `urls-antigas.txt` | todos os endereços do site anterior (páginas e arquivos); o teste exige 200 em cada um |
| `testes/busca.json` | buscas que precisam achar a página certa |

## Publicar

O servidor lê este repositório a cada 2 minutos e remonta o manual quando a pasta muda. Da estação:

```bash
/mnt/trabalho/Projetos/V3RTECH/v3rtech-scripts/tools/manuais.sh publicar v3revent
```

Build local: `MANUAL_DIR=$PWD npm run build` dentro do modelo (veja o README dele). Os arquivos do tema antigo
(`_config.yml`, `_includes`, `_sass`, `Gemfile`, workflow do GitHub Pages, `CNAME`, `assets/zoom-imagem.*`) saíram:
a ampliação das capturas agora vem do modelo. O GitHub Pages deste repositório está desligado.
