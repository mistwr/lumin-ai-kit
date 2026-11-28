---
name: lumin-brand
description: Identidade visual e de naming do universo LUMIN AI (e REBORN AI). Usar sempre que criar ou alterar UI, landing pages, ícones, APKs, ecrãs ou textos de marca de qualquer produto LUMIN (LUMIN Studio, Music, Money, Emergency, Ementas, Webcraft, Animation, IPTV, SD Dialer, MyPoupar+).
metadata:
  origin: LUMIN AI
---

# LUMIN AI — Marca

LUMIN AI é a marca-mãe ("laboratório") de todos os produtos do Miguel Ferreira. Cada produto é `LUMIN <Nome>`.

## Quando ativar

- Novo ecrã, página, componente, ícone ou APK de um produto LUMIN
- Revisão visual ("isto não parece LUMIN")
- Escrever nome, tagline ou descrição de loja de um produto

## Tokens visuais (obrigatórios por defeito)

| Token | Valor |
|---|---|
| `--lumin-bg` | `#07070b` (alternativa: navy profundo `#0a0f1f`) |
| `--lumin-surface` | `#111118` |
| `--lumin-border` | `#1f1f2a` |
| `--lumin-accent` | `#a0ffb8` (verde LUMIN) |
| `--lumin-accent-dim` | `#a0ffb8` a 15% de opacidade |
| `--lumin-text` | `#e8e8f0` |
| `--lumin-muted` | `#8a8a9a` |
| Títulos | **Syne** (700/800) |
| Corpo / mono / números | **Space Mono** |

```css
:root{--lumin-bg:#07070b;--lumin-surface:#111118;--lumin-border:#1f1f2a;--lumin-accent:#a0ffb8;--lumin-text:#e8e8f0;--lumin-muted:#8a8a9a}
body{background:var(--lumin-bg);color:var(--lumin-text);font-family:'Space Mono',monospace}
h1,h2,h3{font-family:'Syne',sans-serif;letter-spacing:-.02em}
.btn-primary{background:var(--lumin-accent);color:#07070b;border-radius:12px;font-weight:700}
```

Google Fonts: `https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Space+Mono:wght@400;700&display=swap`

## Regras

- Dark-first. Modo claro só se pedido.
- O verde `#a0ffb8` é para ações primárias, estados ativos e destaques. Nunca como fundo de áreas grandes.
- Contraste mínimo AA: texto `#07070b` sobre verde; texto claro sobre fundo escuro.
- Mobile-first: o Miguel e os clientes usam sobretudo telemóvel. Alvos de toque ≥ 44px.
- Sem gradientes arco-íris nem "AI purple" genérico.

## Naming

- Produto: `LUMIN <Nome>` (ex.: LUMIN Ementas, LUMIN Emergency).
- Android applicationId: `pt.lumin.<nome>` em minúsculas sem espaços (ex.: `pt.lumin.ementas`, `pt.lumin.portorun`).
- Repos: `lumin-<nome>` em kebab-case.
- Produtos comerciais de broker (Soluções Diferentes) mantêm a marca SD, mas podem usar "powered by LUMIN AI".
