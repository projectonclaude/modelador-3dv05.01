# Genesis v01.05
Modelador 3D para Android, de uso pessoal e offline (sem permissão de internet).

## Build
Envie `genesis-v01_05.zip` e `.github/workflows/apk.yml` ao repositório; o APK sai em Releases.
Local: JDK 17, SDK android-37.1, NDK 28.2.13676358, CMake 3.22.1, Gradle 9.9.4.
Testes do núcleo: `cmake -S . -B build-host && cmake --build build-host && ctest --test-dir build-host`

## Arquitetura
`app` (Kotlin/Compose) → `jni` → `render` (OpenGL ES 3.0) → `core` (C++17, testável em `tests/`).
- Ações: catálogo em `Items.kt` (`Actions`); toque e teclado passam por `MainActivity.execute`
- Tela: `Screen.kt` (slots), `MobileLayout.kt` (topo, gaveta, radial), `Inspector.kt`, `Menus.kt`, `ViewMenu.kt`
- Atalhos: `Shortcuts.kt` (ajuda no menu ☰)
- Cena só é acessada na thread do GL (`queueEvent`); toda operação tem desfazer

## Roadmap Gênesis (estado real)
| Versão | Entregue | Pendente |
|---|---|---|
| 1.3 Escultura inicial | Argila, Máscara, traço estabilizado e interpolado, remesh por voxels | — |
| 1.4 Avançada/retopo | pincel Relaxar, remesh por voxels | retopo manual avançada (há quadrados por 4 toques), processamento assíncrono |
| 1.5 UV | costuras, abertura em ilhas, empacotamento, distorção, UV salvo no .m3d e exportado em GLB (não em OBJ) | seleção múltipla por caixa e arrasto; topologia dinâmica durante o traço |

Acrescentado depois: multiresolução (salva no .m3d), face sets, pino e stitch de UV, painel de escultura/UV e visualizador UV com zoom, shrinkwrap, projeções e relax de UV.

Medições: botão Desempenho. Histórico limitado a 128 MB, contando escultura, UV e níveis.

Segundo plano: remesh e shrinkwrap (cancelar descarta o resultado). Uma camada de escultura e limite de histórico 64/128/256 MB.

Fora desta entrega: várias camadas, UV lado a lado, cache de UV, demais itens do adendo e revisão das versões 1.0–1.2.

Limites: o remesh descarta cores e UV; mudar a topologia descarta UV e costuras; a máscara não é salva no arquivo.

## Licenças
AGP, Gradle, Kotlin, Compose e AndroidX: Apache-2.0.

