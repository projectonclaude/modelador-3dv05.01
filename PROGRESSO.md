# Progresso

A v05 compilou no GitHub Actions e abriu no celular. A v06.0 ainda não foi compilada para Android.
O `core/` passa nos testes em Linux (AddressSanitizer e UBSan), inclusive 600 operações aleatórias com desfazer.

## Escrito
- Base: ponte C++, relatório de falhas, tela Sobre, workflow do APK
- Ver: câmera orbital, gestos, grade, sombreado, MSAA
- Editar: seleção, mover/girar/escalar, extrudar, inset, ponte, mesclar, excluir, corte em loop, subdividir, desfazer
- Cena: várias peças, modo objeto e edição, lista, ocultar, unir
- Arquivos: `.m3d` v3, autosave, importar OBJ/STL, exportar OBJ/STL/GLB
- Teclado: atalhos em tabela única
- Modificadores: espelho, matriz linear, Catmull-Clark, espessura
- Materiais: cor, metálico, rugosidade, textura de imagem ou xadrez com UV automático em caixa
- Escultura: puxar, suavizar, inflar, achatar, agarrar, simetria X, pressão da caneta
- Pintura por vértice

## Falta
- [ ] Gizmo, 3D cursor, chanfro por aresta, faca livre, seleção de vários objetos
- [ ] Importar GLB/glTF e FBX; booleanos (bibliotecas não puderam ser baixadas)
- [ ] Matriz radial, vincos, calcular modificadores em outra thread
- [ ] Costuras, editor UV, mapa normal, emissivo, transparência, material por face
- [ ] Pintura em textura com camadas
- [ ] Escultura: máscara, clay, remesh
- [ ] Biblioteca online de assets (opcional; exigiria permissão de internet)
- [ ] Interface: ícones, paisagem, menu radial, tema claro, inglês, tutorial, remapear atalhos
- [ ] Hierarquia, transformação por objeto, luzes
- [ ] Desempenho: medições no aparelho; ver `OTIMIZACOES.md`
- [ ] Publicação: escolher licença e público, chave de lançamento, SHA-256 do APK

## Decisões
- compileSdk 37.1, targetSdk 36, minSdk 26, só arm64-v8a
- Matemática, testes e leitores de arquivo próprios
- `app/debug.p12` é chave só de teste

## Roteiro de teste no celular
0. Excluir o cubo, adicionar um toro, testar os três modos gráficos em ☰ e ☰ > Renderizar imagem
1. Abre com um cubo; girar, pinça, mover com dois dedos, duplo toque
2. Caneca: "Forma" até Cilindro; toque no topo; Inset 0,15; Extrudar -1,7; "Nada", "Multi", duas faces laterais na mesma coluna (2ª e 5ª de baixo); Extrudar 0,4 e 0,3; "Nada", faces que se olham nos dois braços; "Ponte"
3. Toque com 2 dedos desfaz, com 3 refaz
4. Fechar pelos recentes e reabrir: a caneca volta
5. Material: escolher uma cor, "Xadrez", depois "Imagem…"
6. Modificar: "Espelho", "Suavizar forma", "Aplicar tudo"
7. Pincel: "Subdividir" (no painel Editar) 2 vezes, "Esculpir", depois "Pintar"
8. Mais > exportar GLB e abrir em outro visualizador; salvar e reabrir o projeto
9. Teclado: Shift+A, A, E, G, X, 2, Enter, Ctrl+S
10. Mais > falhas forçadas: o relatório aparece ao reabrir
