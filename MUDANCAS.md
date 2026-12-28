# Mudanças

## Layout mobile (Android ainda não compilado)
- Cabeçalho compacto/expandido com menus de modo, pivô, encaixe, sobreposições, sombreado e raio-X
- Barra lateral sobre a vista, recolhível, esquerda/direita, ferramentas por modo
- Menu radial (toque ou segurar e deslizar) com submenus
- Pendente (motor não tem): outros editores, orientação Local, gizmos, pintura de peso/textura, material/renderizado no visor
- Pendente (interface): ícones no menu radial, opções do encaixe e raio da edição proporcional, testes de gesto/tela

## 06.0 (núcleo testado; Android não compilado)
- Renderizador refeito para GPU fraca: três modos gráficos, resolução dinâmica, vértices compactos (ver `OTIMIZACOES.md`)
- Cena pode ficar vazia; excluir todos os objetos; excluir todas as faces remove o objeto
- Menus no estilo do Blender, barras finas só com ícones, painel embaixo em pé, tela cheia
- Adicionar: círculo, icosfera, cone, toro, grade
- Malha: extrudar faces separadas, cutucar, triangular, tris em quads, duplicar, separar, suavizar, encolher/engordar, aleatorizar, esfera
- Seleção: ligados, ampliar/reduzir, aleatório, alternado, bordas abertas
- Objeto: sombreado suave/plano, girar 90°, recalcular normais, reduzir polígonos
- Modificadores: triangular, suavizar, torcer, afunilar, esferizar
- Pincéis beliscar e vinco, inverter, simetria X/Y/Z; aramado, mais vistas, pivô
- Renderizar imagem PNG; novo projeto
- Arquivo `.m3d` versão 4 (abre os anteriores; versões antigas do app não abrem o novo)
- O workflow compila depuração e lançamento e atualiza o README do repositório

## 05.02.5
- BVH por blocos no pincel, pincel de seleção, próximo objeto com a mesma cor

## 05.02.4
- Chanfro total, faca, caixa, edição proporcional, distribuir
- Suavização opcional, pinceladas no ritmo da tela

## 05.02.3
- Dissolver aresta, inserir vértice, loop/anel, alinhar, passo do encaixe
- Normais só na área do pincel, buffers reaproveitados, índices de 16 bits, descarte fora da câmera, 30 fps opcional

## 05.02.2 (Android não compilado)
- Juntar vértices, preencher buracos, isolar e medir
- Simetria X não aplica mais o efeito duas vezes no centro

## 05.02.1 (Android não compilado)
- Tocar em Pintar abre a roda de cores, agora com matiz, saturação e temperatura
- Ferramentas de objeto: centralizar, pôr no chão, espelhar X/Y/Z, virar normais, triangular
- Pincelada não reenvia os objetos parados

## 05.02 (não compilada no Android)
- Escultura: menos alocação por toque (raio, normais e pesos)
- Cursor do pincel: anel e bolinha seguindo o toque
- Contorno da seleção mais leve
- Exportar não fecha o app se faltar memória

## 05.01
- Nova tela: barra superior curta, ferramentas na lateral com ícones, barra inferior que muda entre Edição e Objeto
- Painel recolhível com transformação (eixo, valor, encaixe), modificadores, material e pincel
- Layout editável: lado das ferramentas, tamanho e nomes dos botões, quais botões em cada barra e a ordem, tela em pé ou deitada
- Roda de cores com brilho, código hex e cores recentes, no lugar das cores fixas
- Toque longo abre um menu; botão para cancelar o arraste; confirmação ao excluir objeto
- Tutorial de 4 passos (pode pular e rever em Mais)
- Informação de desempenho opcional em Mais

Não entrou: textos em `strings.xml` (tradução), gizmo na tela e cubo de orientação.

## 05
Primeira versão que compilou e abriu no celular.
