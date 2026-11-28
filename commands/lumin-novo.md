---
description: Arrancar um projeto novo LUMIN AI (web, SaaS ou Android) com stack, estrutura, marca e deploy já decididos.
---

# /lumin-novo

Cria um projeto novo no universo LUMIN AI.

1. Usa o agente `lumin-architect` para classificar o projeto e decidir o stack com base em: $ARGUMENTS
2. Gera a estrutura de ficheiros (skill `lumin-stack`; para Android, `lumin-android-native` + o template de workflow).
3. Aplica a marca (`lumin-brand`) e textos pt-PT (`lumin-ptpt-copy`).
4. Se tiver dados: migração Supabase inicial multi-empresa com RLS (`lumin-supabase`).
5. Verifica tudo com `lumin-mobile-ship` antes de entregar.
6. Termina com: URL/passo de deploy e o próximo passo para testar com a equipa.
