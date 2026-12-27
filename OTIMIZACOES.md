# Otimizações para GPU mobile fraca

## Medição (malha de 31.744 faces, no computador, não no celular)

| Preparo da malha | Antes | Agora |
|---|---|---|
| Tempo, APK de depuração antigo (-O0) → novo (-O3) | 178 ms | 9 ms |
| Tempo, os dois com -O3 | 26 ms | 9 ms |
| Vértices enviados à GPU | 126.976 | 32.472 |
| Memória de vértices | 5,6 MB | 0,8 MB |

No aparelho os números serão outros; confira em ☰ > Estatísticas.

## Feito na 06.0

**1. C++ sem otimização no APK instalado.** O de depuração usava `-O0`.
```cmake
target_compile_options(${t} PRIVATE -O3 -fno-math-errno -fvisibility=hidden -flto=thin ...)
```
Sem `-ffast-math`, porque os leitores de arquivo dependem de `isfinite()`.

**2. Tudo era reenviado a cada mudança,** até ao tocar para selecionar.
```cpp
// antes:  Surface surf = surface(evaluate(o)); upload(...);   para TODOS os objetos
const uint64_t print = fingerprint(o);
if (item.vao && print == item.print && item.wire == s.wire) continue;  // agora
```

**3. Vértice de 44 para 24 bytes,** cantos iguais compartilhados (`core/src/gpu.cpp`).
```cpp
struct GpuVertex { float x, y, z; uint32_t normal; uint8_t r, g, b, a; uint16_t u, v; };
```

**4. Pixels que não aparecem.** Objetos de perto para longe, verso descartado em malha fechada,
grade desenhada depois.
```cpp
if (it.closed && !s.xray) glEnable(GL_CULL_FACE); else glDisable(GL_CULL_FACE);
```

**5. Profundidade não volta para a RAM** (importante em GPU por blocos).
```cpp
glInvalidateFramebuffer(GL_FRAMEBUFFER, 1, &depth);
```

**6. Resolução dinâmica:** desenha menor durante o gesto e volta ao soltar.

**7. Shaders:** variantes separadas (sem `if` por pixel), vetores de luz constantes, expoente
calculado na CPU, `pow(x,3)` virou `r*r*r`, e luz por vértice no modo Desempenho.

**8. CPU**
- Triângulos e quads convexos não passam mais pelo ear clipping
- Pincel só visita os blocos de faces próximos (antes, a malha toda a cada toque)
- Vértices do arraste e pesos da edição proporcional calculados uma vez por gesto
- Toque em objeto descarta pela caixa antes de testar as faces
- Enquadrar não junta mais todas as malhas numa cópia

**9. Outros:** índices de 16 bits, textura com mipmap bilinear, contorno com um só buffer,
grade e cursor enviados uma vez, contorno escuro oculto ao mover malha densa,
ferramenta *Reduzir polígonos*.

## Ainda dá para fazer (por ganho provável)

1. **Histórico copia a cena inteira a cada ação** (`checkpoint`, em `edit.cpp`):
   `s.undo.push_back({s.objects, ...})`. Guardar `shared_ptr<const Mesh>` e copiar só o que mudar
   economiza muita RAM e tempo em cenas grandes.
2. **Pincel reenvia o objeto ativo inteiro** a cada toque (`buildObjects`). Atualizar só o trecho
   alterado com `glBufferSubData`.
3. **Malha preparada na thread de desenho.** Mover `evaluate` + `buildGpuMesh` para outra thread.
4. **Autosave serializa tudo a cada 60 s** (`ProjectStore.autosave`). Pular se nada mudou.
5. **Textura copiada pixel a pixel** em Kotlin (`readTexture`). Fazer a conversão em C++.
6. Reordenar índices para o cache de vértices (meshoptimizer), dividir malhas grandes em pedaços
   para descarte parcial, compressão ETC2/ASTC.
7. Medir no aparelho com o Android GPU Inspector antes de ir além.
