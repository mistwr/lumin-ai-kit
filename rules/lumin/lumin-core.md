> Estende [common/coding-style.md](../common/coding-style.md) e [common/security.md](../common/security.md).

# LUMIN AI — Regras base

- Responder e escrever documentação em **pt-PT**. Código, nomes de variáveis e commits em inglês.
- Stack por defeito: ver skill `lumin-stack`. Hosting web = Netlify. **Não usar Vercel nem Railway.**
- Backend = Supabase com RLS em todas as tabelas; SaaS sempre multi-empresa (`company_id`).
- Android = nativo (Kotlin + Compose), `applicationId` `pt.lumin.<nome>`, build em GitHub Actions.
- Entregar ficheiros completos e verificados (`node --check`, sem aspas tipográficas) — ver `lumin-mobile-ship`.
- Nunca colocar chaves, tokens ou passwords em código, HTML ou commits.
- Preferir entregas que funcionam já a protótipos ou explicações longas.
