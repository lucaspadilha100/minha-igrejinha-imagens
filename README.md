# Imagens do Minha Igrejinha

Fotos e pinturas dos santos usadas pelo app, servidas pelo Cloudflare Pages.
O crédito de cada imagem (obra, autor, licença e origem) está na ficha do santo, no repositório do app, e aparece na tela Créditos.

- Arquivo novo entra com nome novo: o cache é de um ano.
- `_headers` libera o acesso de outros endereços (o app desenha o santinho e o cartaz com a foto).

## Vozes
`vozes/antonio/<xx>/<sha1 da fala>.mp3`: as falas do Evangelho e do santo do dia, narradas com antecedência. Quem grava: `scripts/instagram/guardar-falas.py`, no repositório do app. O robô do Instagram usa estas antes de pedir a voz na hora.
