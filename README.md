# Genesis v01.02
Modelador 3D para Android, de uso pessoal e offline (sem permissão de internet).

## Build
Envie `genesis-v01_02.zip` e `.github/workflows/apk.yml` ao repositório; o APK sai em Releases.
Local: JDK 17, SDK android-37.1, NDK 28.2.13676358, CMake 3.22.1, Gradle 9.9.4.
Testes do núcleo: `cmake -S . -B build-host && cmake --build build-host && ctest --test-dir build-host`

## Arquitetura
`app` (Kotlin/Compose) → `jni` → `render` (OpenGL ES 3.0) → `core` (C++17, testável em `tests/`).
- Ações: catálogo em `Items.kt` (`Actions`); toque e teclado passam por `MainActivity.execute`
- Tela: `Screen.kt` (slots), `MobileLayout.kt` (topo, gaveta, radial), `Inspector.kt`, `Menus.kt`, `ViewMenu.kt`
- Atalhos: `Shortcuts.kt` (ajuda no menu ☰)
- Cena só é acessada na thread do GL (`queueEvent`); toda operação tem desfazer

## Backlog v01.03
CPU+GPU, ring/staging buffers, menos RAM; iluminação configurável; escultura (normais locais, simetria).

## Licenças
AGP, Gradle, Kotlin, Compose e AndroidX: Apache-2.0.

## v01.03

Menu Vista: **Iluminação** (4 presets, direção, intensidade, ambiente) e **Malha** (subdivisão 1x–3x, contagem de polígonos).
LOD automático, reenvio parcial à GPU, medidor, subdivisão local, falloff e trava de eixo.
