---
name: lumin-mobile-ship
description: Workflow de entrega para quem edita e publica pelo telemóvel (GitHub web + Netlify). Evita JS corrompido por copy-paste, ficheiros truncados e deploys partidos. Usar antes de entregar código para colar no GitHub ou fazer commit/deploy.
metadata:
  origin: LUMIN AI
---

# LUMIN AI — Entregar código para edição mobile

O Miguel cola e edita ficheiros pela interface web do GitHub no telemóvel. O problema recorrente é **JavaScript corrompido** (ficheiros cortados a meio, aspas "inteligentes", caracteres invisíveis).

## Regras de entrega

1. **Ficheiro completo, nunca diffs parciais** para ficheiros que vão ser colados à mão.
2. Ficheiros grandes → dividir em módulos < ~800 linhas, ou entregar como ficheiro descarregável / commit direto.
3. Só ASCII em código e identificadores; acentos apenas dentro de strings e HTML.
4. Sem aspas tipográficas (`“ ” ‘ ’`) nem `…` em código.
5. Terminar ficheiros JS/HTML com um marcador: `// FIM DO FICHEIRO — <nome>` para confirmar que a colagem não cortou.
6. Preferir commit direto (git/`gh`) a pedir colagem manual sempre que houver acesso ao repo.

## Verificação antes de dizer "está pronto"

```bash
# caracteres problemáticos
grep -nP '[\x{201C}\x{201D}\x{2018}\x{2019}\x{2026}\x{00A0}\x{200B}]' ficheiro.js && echo "LIMPAR"
# sintaxe JS
node --check ficheiro.js
# JS embutido em HTML
python3 - <<'PY'
import re,subprocess,sys
h=open('index.html',encoding='utf8').read()
for i,s in enumerate(re.findall(r'<script(?![^>]*src)[^>]*>(.*?)</script>',h,re.S)):
    open(f'/tmp/s{i}.js','w').write(s)
    r=subprocess.run(['node','--check',f'/tmp/s{i}.js']);sys.exit(r.returncode) if r.returncode else None
print('OK')
PY
```

## Deploy

- Web: push para `main` → Netlify faz deploy automático. Confirmar o URL de preview antes de dizer que está publicado.
- Android: push → GitHub Actions gera o APK/AAB como artefacto (ver `lumin-android-native`).
