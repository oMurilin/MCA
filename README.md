# CSE Tools — site de downloads

Página pública com os instaladores dos programas da CSE Tools (GitHub Pages).

- `index.html` é **gerado** por `python -m identidade_lt.site` (repositório identidade-lt) a partir das versões
  publicadas no OneDrive. A publicação de cada programa (`Publicar versão.bat`) regera e envia sozinha.
- `emitir/` é a página de emissão de licenças pelo celular (estática). Ela não contém nenhuma chave: a chave de
  emissão é importada no aparelho, cifrada com senha (`Exportar chave para o celular.bat`).
