---
name: lumin-stack
description: Stack técnico por defeito dos projetos LUMIN AI — Supabase, Netlify, HTML single-file, GitHub, Next.js para apps maiores, Android nativo para APKs. Usar ao planear, escolher tecnologia, criar um projeto novo ou fazer deploy.
metadata:
  origin: LUMIN AI
---

# LUMIN AI — Stack por defeito

## Decisão rápida

| Tipo de projeto | Stack |
|---|---|
| Landing, ferramenta simples, simulador, comparador | **HTML single-file** (HTML+CSS+JS num só `index.html`) → Netlify |
| SaaS multi-utilizador (CRM, dialer, dashboards) | **Next.js 15 + Supabase** → Netlify |
| App Android | **Android nativo (Kotlin + Jetpack Compose)**, sem Capacitor → APK via GitHub Actions → Google Play |
| Backend, auth, dados, storage, realtime | **Supabase** (Postgres + RLS + Edge Functions) |
| Voz / chamadas IA | LiveKit Agents + SIP, ou Twilio + Groq |

## Restrições

- **Não usar Vercel nem Railway** (abandonados desde out 2026). Hosting web = **Netlify**.
- Desenvolvimento é feito sobretudo no telemóvel, pela interface web do GitHub: prefere poucos ficheiros e ficheiros completos (ver `lumin-mobile-ship`).
- Sem build local garantido: tudo o que precisa de compilar compila em **GitHub Actions**.
- Segredos só em variáveis de ambiente (Netlify env, GitHub Secrets, Supabase secrets). Nunca no HTML nem no repo.
- A `anon key` do Supabase pode estar no cliente **apenas** com RLS ativo em todas as tabelas.

## Estrutura de projeto novo (web)

```
lumin-<nome>/
├── index.html          # single-file quando possível
├── netlify.toml
├── supabase/migrations/
├── README.md           # pt-PT
└── .github/workflows/  # checks (lint, html-validate)
```

`netlify.toml` mínimo:

```toml
[build]
  publish = "."
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

## Modelo de negócio a ter em conta

Construir para uso interno → testar com as equipas de vendas → vender a outros brokers. Logo: **multi-empresa desde o início** (coluna `company_id` + RLS), white-label simples (logo/cores por empresa).
