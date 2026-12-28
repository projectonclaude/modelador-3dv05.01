# Arquitetura
`app (Kotlin/Compose) -> jni -> render -> core (C++17, sem Android)`. Na fase 0, `jni` chama o `core` direto.

- `app/` telas, comandos (`Commands.kt`), relatório de falhas
- `core/` lógica testável em Linux
- `render/` OpenGL ES 3.0 (fase 1)
- `jni/` ponte fina e captura de sinais
- `tests/` testes do núcleo

Caminho de teste: botão -> `Commands` (`core.ping`) -> `NativeBridge` -> `bridge.cpp` -> `m3d::runCommand` -> texto na tela.
Threads de render e de trabalho entram quando houver o que rodar nelas.

Desde a fase 1: `render/` desenha a cena do `core`. Câmera e malha só são acessadas na thread do GL (`queueEvent`).

Fase 2: seleção, edição e histórico em `core/src/edit.cpp`, testáveis sem Android.

Fase 3: arquivos em `core/src/io.cpp`; autosave em `ProjectStore.kt`; atalhos em `Shortcuts.kt`.

Fases 4 e 5: `modifiers.cpp` (modificadores, superfície), `brush.cpp` (escultura e pintura).
