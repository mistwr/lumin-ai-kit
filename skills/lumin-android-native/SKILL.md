---
name: lumin-android-native
description: Criar, compilar e publicar apps Android nativas LUMIN (Kotlin + Jetpack Compose, sem Capacitor), com build de APK/AAB em GitHub Actions e checklist da Google Play Console. Usar para qualquer APK LUMIN (Emergency, Ementas, Animation, Porto Run, Studio, etc.).
metadata:
  origin: LUMIN AI
---

# LUMIN AI — Android nativo

## Padrões

- Kotlin + Jetpack Compose + Material 3 com o tema LUMIN (ver `lumin-brand`).
- `applicationId = "pt.lumin.<nome>"`, `minSdk 24`, `targetSdk` = o exigido atualmente pela Google Play (confirmar na consola).
- Sem Capacitor/Cordova/WebView-wrapper, salvo pedido explícito.
- Multilíngue com `res/values/strings.xml` (pt-PT por defeito) + `values-en`, `values-es`, etc.
- Arquitetura: ver skill `android-clean-architecture` (UI → ViewModel → Repository).
- Dados remotos: Supabase (`io.github.jan-tennert.supabase`) ou Retrofit.

## Build sem PC

O APK é gerado em GitHub Actions — template em `templates/android-build.yml` (copiar para `.github/workflows/`).

Secrets necessários no repo (Settings → Secrets → Actions):
- `KEYSTORE_BASE64` — keystore em base64
- `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`

Sem secrets, o workflow gera um APK *debug* para testar.

> Guardar a keystore de upload em local seguro. Perder a keystore = não conseguir atualizar a app (a menos que use Play App Signing, que deve estar ativo).

## Checklist Google Play

- [ ] Play App Signing ativo; enviar **AAB** (não APK) para produção
- [ ] Ícone 512×512, gráfico de destaque 1024×500, ≥ 2 capturas de ecrã de telemóvel
- [ ] Descrição curta (≤ 80 caracteres) e completa (≤ 4000) em pt-PT (ver `lumin-ptpt-copy`)
- [ ] Política de privacidade num URL público
- [ ] Formulário de Segurança dos dados preenchido de acordo com o que a app recolhe realmente
- [ ] Classificação de conteúdo (questionário IARC)
- [ ] Público-alvo: se incluir menores, cumprir a política Famílias
- [ ] Conta pessoal nova: **teste fechado com ≥ 12 testadores durante 14 dias** antes de pedir acesso a produção (confirmar requisito atual na consola)
- [ ] Permissões sensíveis (localização em segundo plano, SMS, chamadas, acessibilidade) exigem declaração e justificação
