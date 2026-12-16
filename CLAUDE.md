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

## Contexto do redesenho (dez/2026)

O gestor (Bruno) quer enxugar as abas que a equipe não usa e modernizar a estética. Abas atuais (`TITLES` / `showPage`):
Dashboard, Carteira, Performance, Comitê, Teses, Carta do Gestor, Simulador, Calendário Macro, Dados Macro,
Trainees, Onboarding (Manual do Membro), Preços Manuais, Análise por Período, Gestão de Risco, Scorecard, FAQ.
Sempre pergunte quais abas sair antes de remover; não decida sozinho.

Problemas conhecidos para resolver junto:
- Vários números são fixos no HTML e estão desatualizados: métricas de risco da aba Performance (Sharpe, VaR, Alpha…),
  Scorecard, "Performance por período", card "Posições ativas" e arrays `MONTHLY_*`. O ideal é calcular a partir da API.
- Derivativos: o IBOVL210/220 Bull Spread venceu em dez/2026 e deve aparecer como **encerrado** (opacity 0.45,
  line-through, pill "Encerrado"); o P&L não foi lançado na cota por decisão do gestor.
- A aba Preços Manuais usa `PUT /api/preco-manual` com campos errados (`data_ref`); o backend aceita `POST` com `data`.
- Atas, teses, trainees, pendências e FAQs usam `window.storage`, que não existe no navegador: nada é salvo.
- Organograma e rodapé ainda mostram o Davi como Head; o gestor agora é o Bruno.
- Calendário macro só tem 2026; falta 2027.
- A aba "Análise por Período" está quebrada: o menu chama `showPage('analise')`, mas não existe `<div id="page-analise">` no HTML (as funções `analisarPeriodo` etc. existem, o bloco HTML se perdeu).
- Mostre uma prévia (ou descreva) as mudanças visuais antes de publicar na `main`, porque publicar muda o site da equipe na hora.
