# Modelador 3D

Modelagem 3D no Android, offline, com menus no estilo do Blender e feito para GPU fraca.
**Versão 06.0, em teste.**

## Gerar o APK (GitHub)

1. Envie `m3d-v06_0.zip` para a raiz do repositório.
2. Troque o conteúdo de `.github/workflows/apk.yml` pelo novo. Só precisa fazer isso uma vez:
   o GitHub ignora o `apk.yml` que está dentro do zip.
3. Espere o workflow terminar e baixe em **Releases** o APK **sem** `-debug` (bem mais rápido).

A cada envio no ramo principal o workflow também sobrescreve este README (`unzip -o`) pelo do zip.

**Atenção ao trocar de APK:** o de lançamento (`io.github.m3d`) instala como um app separado do de
depuração (`io.github.m3d.debug`). No antigo, use *Salvar projeto*; no novo, *Abrir ou importar*.

### Chave de assinatura
Sem Secrets, o APK de lançamento usa a chave pública de teste `app/debug.p12`: serve para testar,
não para publicar. Para usar a sua, crie os Secrets `M3D_KEYSTORE_B64`, `M3D_KEYSTORE_PASSWORD`,
`M3D_KEY_ALIAS` e `M3D_KEY_PASSWORD`. Ao trocar de chave é preciso desinstalar antes (salve o projeto).

## Como usar

| Gesto | Efeito |
|---|---|
| 1 dedo arrastando | girar a vista, ou usar a ferramenta escolhida |
| 2 dedos | mover e aproximar |
| toque duplo | enquadrar tudo |
| toque com 2 / 3 dedos | desfazer / refazer |
| segurar | menu rápido |

- **Topo:** ☰ (arquivo, gráficos, janela), modo Objeto/Edição, menus *Vista, Selecionar, Adicionar,
  Objeto* (ou *Malha, Vértice, Aresta, Face*), desfazer, refazer e painel.
- **Lateral:** ferramentas, só com ícones.
- **Embaixo:** botões do modo; ao transformar aparecem os eixos, ao esculpir os pincéis.
- **Painel:** Transformar, Modificar, Material, Pincel e Cena (lista de objetos).
- **Tela cheia:** ☰ > Tela cheia.

A cena pode ficar vazia: apague o último objeto ou use *Objeto > Excluir todos*.

## Gráficos (☰)

| Modo | Luz | Resolução parado / em gesto | Suavização |
|---|---|---|---|
| Desempenho | por vértice | 75% / 50% | não |
| Equilibrado | por pixel | 100% / 65% | 2x |
| Qualidade | por pixel | 100% / 100% | 4x |

Aparelhos com até 4 GB começam em *Desempenho*.

## Documentos
- `OTIMIZACOES.md`: o que foi otimizado, com trechos de código, e o que ainda dá para fazer
- `BLENDER.md`: menus e funções do Blender 3.6.8 e o que existe aqui
- `MUDANCAS.md`, `PROGRESSO.md`, `ARQUITETURA.md`

Testar o núcleo no computador:
`cmake -S . -B build-host && cmake --build build-host && ctest --test-dir build-host --output-on-failure`
