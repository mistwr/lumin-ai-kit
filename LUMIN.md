# LUMIN AI Engineering Kit

Kit de engenharia para o Claude Code do universo **LUMIN AI**. É um fork do [ECC](https://github.com/affaan-m/ECC) (licença MIT) com tudo o que o ECC traz, mais uma camada LUMIN.

## O que vem incluído

**Do ECC (tudo):** 72 agentes, 328 skills, 99 comandos, hooks de qualidade e segurança, memória contínua, regras por linguagem e o scanner AgentShield.

**Camada LUMIN AI:**

| Tipo | Nome | Para quê |
|---|---|---|
| Skill | `lumin-brand` | Cores (#07070b, #a0ffb8), fontes Syne + Space Mono, naming `LUMIN <Nome>` e `pt.lumin.<nome>` |
| Skill | `lumin-stack` | Stack por defeito: HTML single-file, Next.js + Supabase, Netlify, Android nativo. Sem Vercel/Railway |
| Skill | `lumin-supabase` | Multi-empresa com RLS, roles super_admin → admin → supervisor → vendedor, migrações |
| Skill | `lumin-ptpt-copy` | pt-PT (não pt-BR), formatos PT, RGPD, telecom/energia, ANACOM |
| Skill | `lumin-mobile-ship` | Entrega para quem edita no telemóvel pelo GitHub web: ficheiros completos, sem JS corrompido |
| Skill | `lumin-android-native` | Kotlin + Compose, build de APK/AAB em GitHub Actions (template incluído), checklist Google Play |
| Agente | `lumin-architect` | Planeia projetos novos já com o stack LUMIN |
| Agente | `lumin-ptpt-reviewer` | Revê textos para pt-PT e RGPD antes de publicar |
| Agente | `lumin-android-builder` | Resolve builds Android que falham e prepara releases |
| Comando | `/lumin-novo` | Arranca um projeto LUMIN do zero |
| Comando | `/lumin-ship` | Verifica tudo antes do push/deploy |
| Regras | `rules/lumin/` | Regras base e de UI LUMIN |

## Instalar no Claude Code

1. Coloca este repositório no teu GitHub (ex.: `mistwr/lumin-ai-kit`).
2. Dentro do Claude Code:

```
/plugin marketplace add https://github.com/mistwr/lumin-ai-kit
/plugin install lumin-ai@lumin-ai
```

3. Regras (os plugins do Claude Code não instalam regras): copia `rules/common`, `rules/web`, `rules/typescript`, `rules/kotlin` e `rules/lumin` para `~/.claude/rules/`.

Os comandos ficam com o prefixo do plugin, por exemplo `/lumin-ai:lumin-novo` e `/lumin-ai:plan`.

> Não instales o ECC original ao mesmo tempo, para não duplicares agentes e hooks.

## Instalação seletiva (CLI)

```
./install.sh --profile lumin --target claude
```

O perfil `lumin` = perfil `developer` do ECC + skills LUMIN. O módulo `lumin-ai` também faz parte dos perfis `developer` e `full`.

## Atualizar a partir do ECC

```
git remote add upstream https://github.com/affaan-m/ECC.git
git fetch upstream && git merge upstream/main
```

Depois corre `npm run catalog:sync` e `npm run command-registry:write` para atualizar as contagens.

## Créditos e licença

Baseado no ECC de Affaan Mustafa, licença MIT. O ficheiro `LICENSE` original mantém-se. As adições LUMIN AI estão sob a mesma licença.
