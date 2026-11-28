---
description: Verificar e publicar alterações de um projeto LUMIN (checks de JS/HTML, segredos, pt-PT, RLS) antes do push/deploy.
---

# /lumin-ship

1. Corre as verificações de `lumin-mobile-ship` (caracteres problemáticos, `node --check`, scripts embutidos em HTML).
2. Procura segredos expostos (chaves Supabase `service_role`, tokens, passwords) — usa o `security-reviewer` se houver dúvidas.
3. Chama `lumin-ptpt-reviewer` nos ficheiros com texto visível alterados.
4. Se houver migrações Supabase: confirma RLS em todas as tabelas novas.
5. Mostra um resumo do que vai ser publicado e só faz commit/push depois de confirmação.
