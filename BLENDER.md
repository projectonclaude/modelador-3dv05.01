# Blender 3.6.8 x Modelador 3D

Legenda: ✅ existe · ◐ versão simplificada · ❌ falta. Lista das funções principais.

## Barra superior
- **File:** ✅ New, Open, Save · ✅ Import OBJ/STL · ✅ Export OBJ/STL/glTF(GLB) · ❌ Open Recent, Revert, Recover, Save As/Copy, Link, Append, FBX, Alembic, USD, PLY
- **Edit:** ✅ Undo, Redo · ◐ Preferences (layout, gráficos) · ❌ Undo History, Repeat Last, Adjust Last Operation, Menu Search, Batch Rename
- **Render:** ◐ Render Image (salva a vista em PNG) · ❌ Render Animation, motores Eevee/Cycles
- **Window:** ✅ Fullscreen · ◐ Screenshot (render) · ❌ várias janelas
- **Help:** ◐ Tutorial, atalhos, Sobre
- **Workspaces:** ✅ Modeling, Sculpting · ◐ Texture Paint (por vértice), Shading · ❌ UV Editing, Animation, Rendering, Compositing, Geometry Nodes, Scripting

## Vista 3D
- **View:** ✅ Frame All/Selected, Front/Back/Right/Left/Top/Bottom, Persp/Ortho, Toggle Toolbar/Sidebar, Local View (Isolar) · ❌ Cameras, Fly/Walk, Viewport Render
- **Shading/Overlays:** ✅ Solid, Wireframe, X-Ray, Grid, Statistics · ❌ Material Preview, Rendered, MatCap
- **Pivot/Snap:** ✅ Median, Bounding Box, Origem · ◐ Snap por incremento, Proportional Editing · ❌ 3D Cursor, Individual Origins, snap em vértice/face, orientações

## Modo Objeto
- **Select:** ◐ próximo objeto, mesma cor, lista · ❌ seleção de vários objetos, Box, Select by Type
- **Add > Mesh:** ✅ Plane, Cube, Circle, UV Sphere, Ico Sphere, Cylinder, Cone, Torus, Grid · ❌ Monkey
- **Add > outros:** ❌ Curve, Surface, Metaball, Text, Volume, Grease Pencil, Armature, Lattice, Empty, Image, Light, Camera, Speaker, Force Field, Collection
- **Object:** ✅ Duplicate, Delete, Join, Show/Hide, Shade Smooth/Flat/Auto Smooth, Mirror · ◐ Transform, Snap, Apply (só modificadores) · ❌ Set Origin, Clear, Duplicate Linked, Parent, Collection, Relations, Constraints, Convert, Quick Effects

## Modo Edição
- **Select:** ✅ All, None, Invert, Linked, More/Less, Random, Checker Deselect, Non Manifold (bordas), Edge Loops/Rings, Box, Brush (Circle) · ❌ Lasso, Similar, Sharp Edges, Side of Active, Mirror
- **Mesh:** ✅ Duplicate, Separate, Delete, Merge by Distance, Recalculate Normals, Flip Normals, Fill holes, Decimate · ◐ Knife (entre 2 vértices) · ❌ Split, Bisect, Knife Project, Convex Hull, Symmetrize
- **Vertex:** ✅ Merge at Center, Smooth, Connect (faca) · ❌ Bevel Vertices, Rip, Slide, Vertex Groups, Shape Keys
- **Edge:** ✅ Loop Cut, Subdivide, Dissolve, Bridge (entre faces) · ◐ Bevel (chanfra tudo) · ❌ Screw, Edge Slide, Rotate Edge, Crease, Seam, Sharp
- **Face:** ✅ Extrude, Extrude Individual, Inset, Poke, Triangulate, Tris to Quads, Fill · ❌ Solidify (use o modificador), Wireframe, Grid Fill, Beautify, Intersect, Boolean
- **Deformar:** ✅ Shrink/Fatten, To Sphere, Randomize · ❌ Push/Pull, Shear, Warp, Bend
- **UV:** ◐ projeção em caixa automática · ❌ Unwrap, Smart UV, editor UV

## Modificadores
- ✅ Array (linear), Mirror, Solidify, Subdivision Surface, Triangulate, Smooth, Cast (esfera), Simple Deform (Twist, Taper) · ◐ Decimate (como ferramenta)
- ❌ Bevel, Boolean, Build, Edge Split, Mask, Multiresolution, Remesh, Screw, Skin, Weld, Wireframe, Geometry Nodes, Armature, Curve, Displace, Hook, Lattice, Mesh Deform, Shrinkwrap, Surface Deform, Warp, Wave, Data Transfer, Weighted Normal, UV Project

## Escultura
- ✅ Draw (Puxar), Smooth, Inflate, Flatten, Grab, Pinch, Crease, inverter, simetria X/Y/Z
- ❌ Clay, Clay Strips, Layer, Blob, Scrape, Snake Hook, Pose, Nudge, Cloth, Mask, Face Sets, Dyntopo, Remesh

## Pintura e material
- ◐ Draw e Fill por vértice · ❌ Soften, Smear, Clone, Mask, camadas, pintura em textura
- ◐ Cor, metálico, rugosidade e textura por objeto · ❌ nós de material, vários materiais por objeto, transparência, mapa normal

## Sistemas inteiros que faltam
Animação e timeline, rigging, nós, luzes e câmeras, física e partículas, composição, vídeo e scripts Python.
