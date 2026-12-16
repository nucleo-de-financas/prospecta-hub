# Prospecta FIM — Hub (frontend)

Este repositório guarda só o Hub: um arquivo único `index.html` (HTML + CSS + JS, Chart.js via CDN), publicado pelo
GitHub Pages em https://nucleo-de-financas.github.io/prospecta-hub/. Escreva sempre em português.

- O Hub lê a API do backend em `API_URL` (hoje https://web-production-9a18564a.up.railway.app).
- O backend, as regras do fundo e toda a documentação ficam em `nucleo-de-financas/prospecta-backend`
  (leia o `CLAUDE.md` e a pasta `docs/` de lá, especialmente `docs/infra_backend_hub.md`, que explica o que é estático no Hub).
- O array `CARTEIRA` do Hub precisa espelhar a última entrada de `CARTEIRAS` do `main.py`, com os pesos somando 1.0.
  Classes válidas (`cls`): `RF Brasil`, `RF Global`, `Ações BR`, `Ações Globais`, `Commodities`, `Cripto`.
- Preserve o contrato com a API (endpoints e formatos) e as funções existentes ao redesenhar.
- O login (`LOGIN_USER`/`LOGIN_PASS`) fica no próprio HTML e é visível para qualquer um que leia o código: não é segurança real.
- Antes de publicar: extraia o `<script>` principal e rode `node --check`; confira que não há nada depois do `</html>`.
