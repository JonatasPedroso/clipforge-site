# Site do ClipForge (docs/site)

Site estático, sem build e sem dependência externa, publicado no GitHub Pages num repositório público separado
(o app continua no repositório privado). Serve para a tela de consentimento do Google (página inicial, política
de privacidade e termos) e para os cadastros das outras redes (exclusão de dados e retorno do OAuth).

| Caminho | Página |
|---|---|
| `/` | Página inicial |
| `/privacidade/` | Política de privacidade |
| `/termos/` | Termos de uso |
| `/excluir-dados/` | Como desconectar e apagar os dados |
| `/en/...` | As mesmas quatro páginas em inglês (`/en/privacy/`, `/en/terms/`, `/en/delete-data/`) |
| `/oauth/retorno/<rede>/` | Repassa `code` e `state` para a API local (não mexer sem mudar a API) |
| `/404.html` | Página de erro do GitHub Pages |

- `.nojekyll` faz o GitHub Pages servir as pastas como estão.
- Links entre páginas são relativos: o site funciona numa subpasta (`https://<usuario>.github.io/clipforge-site/`).
- Estilo em `assets/styles.css`; tema claro/escuro pelo sistema. Logo em `assets/` (cópia reduzida de `docs/brand`).
- Mudou algo no app que mexe em dados (escopo novo, dado novo enviado à IA, rede nova)? Atualize a política nas
  duas línguas e a data de vigência.

## Publicar

1. Crie o repositório público do site uma vez: `gh repo create <dono>/clipforge-site --public`.
2. Rode `.\scripts\publish-site.ps1 -Repo <dono>/clipforge-site`. O script clona o repositório do site numa
   pasta temporária, espelha `docs/site` na raiz, faz commit se algo mudou e envia. Não mexe neste repositório.
3. No primeiro envio, ative o Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
4. Confira as URLs e use-as no Google Cloud Console (Branding: página inicial, política e termos).
