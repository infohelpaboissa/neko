# Adendo: sugestões de melhoria

**Data:** 16/12/2026.
**Origem:** comparação deste repositório com os 51 repositórios públicos do [GoogleChrome](https://github.com/GoogleChrome), feita pelo TI com o Claude Code.
**Como foi feito:** só leitura (árvore, README e configurações via API). Nenhum código foi alterado.
**Formato:** cada sugestão aponta a evidência neste repo e o exemplo correspondente lá. Esforço: P (horas), M (1 a 2 dias), G (uma semana ou mais).

## 1. Decidir o destino do fork
- **O quê:** se não houver mudança própria planejada, apagar o fork e usar a imagem do upstream [m1k1o/neko](https://github.com/m1k1o/neko). Se for manter, sincronizar toda semana.
- **Por quê:** em 16/12/2026 o fork não tinha nenhum commit próprio e estava 93 commits atrás, inclusive correções das imagens Chrome e Chromium.
- **Inspiração:** [lighthouse `cron-weekly.yml`](https://github.com/GoogleChrome/lighthouse/blob/HEAD/.github/workflows/cron-weekly.yml) (rotina agendada). A ligação com o GoogleChrome aqui é fraca: o que importa é decidir manter ou não.
- **Esforço:** P · **Impacto:** médio

---
Este adendo é ponto de partida, não decisão: confira a evidência antes de aplicar. Apague o arquivo quando as sugestões forem tratadas.
