# Método L.O - PRD

## Stack
React + Vite, FastAPI, Supabase Auth, MongoDB

## Core Features
- CPF auth, 1-device session, Admin panel
- Radar de Jogo (FB with GREEN/RED scoreboard, Junção, Regiões)
- Gestão de Banca, Horizontal/Vertical layout
- Auto-expire subscriptions, Active tab persistence

## Em Construção Tab
- Password-protected (13052017), synced with RadarTab
- Análise Igualitários: minority color reference counting

### Multi-Strategy Signal System (Jul-Aug 2026)
- **Admin → Estratégias tab**: CRUD via MongoDB API (shared with all users)
- Trigger: when latest giro is a trigger number → fires immediately
- Signal: ENTRADA CONFIRMADA with entry numbers, 3 attempts
- Scoring: GREEN/RED per strategy in PLACAR section (always visible)
- Signal disappears after GREEN or 3 REDs, re-fires on next trigger
- **API-backed**: POST/PUT/DELETE admin-only, GET for all authenticated users
- SinaisTab polls /api/strategies every 5s

## Completed Features (Aug 2026)
- Multi-strategy signal configuration in Admin panel
- Array-based trigger numbers replacing Alto/Médio/Baixo
- "Cor Oposta = LOSS imediato" logic
- Individual Win/Red scoreboards per strategy
- Signal trigger re-arming (fires on every trigger number appearance)
- Estratégia FB duplicate Win counting fix
- pymongo Railway deployment fix (cleaned requirements.txt)
- Admin login fix (passlib → direct bcrypt for Python 3.12)
- **Strategy API auth fix**: Migrated strategy CRUD from raw fetch() to centralized adminApi pattern
- **Scroll fix**: CORRIGIR/LIMPAR buttons no longer jump to top of page (scroll position preserved)
- **Action buttons placement**: Added CORRIGIR/LIMPAR right after keyboard in vertical layout for easier access

## Deployment Notes
- Emergent preview: working 100%
- Railway: user needs to Save to GitHub → merge conflict branch → Railway auto-deploys
- GitHub repo: metodolo/metodol.o

## Upcoming
- P2: Persist daily runs/numbers for historical analysis
- P2: Automatic mode with external API
- P3: Custom domain

## 2026-12-02 — Sync Radar de Jogo <-> Em Construção (SinaisTab)
- Workspace atualizado com o código mais recente do GitHub (metodolo/metodol.o, main), que tinha SinaisTab
- Sincronização trocada de polling do localStorage (300ms) por eventos CustomEvent (add/undo/clear) entre RadarTab e SinaisTab
- Corrige: repetidos com radar cheio, CORRIGIR/LIMPAR não sincronizavam, Construção forçava radar a 14, perda de números em cliques rápidos
- Testado: iteration_26.json, 100% aprovado

## 2026-12-07 — Em Construção: marcar números no histórico
- Clicar numa bolinha do histórico (2000) acende todos os iguais; clicar de novo apaga; vários números juntos; combina com regiões
- Contagem "Nx" de cada número marcado acima do histórico (clicável para desmarcar); LIMPAR FILTRO e LIMPAR também desmarcam
