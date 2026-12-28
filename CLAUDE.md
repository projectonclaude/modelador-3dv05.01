# Modelador 3D (Android): instruções para o Claude Code

Responder em português. O usuário não é programador: explicar os passos no computador de forma simples.

## Estado
A v05 compila e abre no celular. A v06.0 ainda não foi compilada para Android; ver `MUDANCAS.md`. Não acrescentar funções antes de o app abrir e passar no roteiro do `PROGRESSO.md`.

## Primeira tarefa
1. Ler `PROGRESSO.md` e `ARQUITETURA.md`; as regras de cada área estão em `.claude/skills/`
2. Conferir o ambiente: JDK 17, SDK `android-37.1`, build-tools 36.0.0, NDK 28.2.13676358, CMake 3.22.1
3. Não há `gradlew` no repositório: criar com `gradle wrapper --gradle-version 9.9.4`, ou abrir no Android Studio
4. `./gradlew assembleDebug` e corrigir os erros um a um (Kotlin, JNI, `render/`)
5. Instalar no celular (`adb install -r app/build/outputs/apk/debug/app-debug.apk`) e seguir o roteiro; usar `adb logcat` nas falhas

## Testar o núcleo
`cmake -S . -B build-host && cmake --build build-host && ctest --test-dir build-host --output-on-failure`

No Windows, os sanitizers do `CMakeLists.txt` podem não funcionar com o compilador local; rodar no WSL.

## Regras
- `core/` não depende do Android; toda operação tem desfazer e teste
- Cena só é acessada na thread do GL (`queueEvent`)
- Não commitar chave de lançamento
