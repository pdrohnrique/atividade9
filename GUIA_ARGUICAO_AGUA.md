# Guia para arguição: água procedural

## Efeitos no Shader Graph

1. **Ondas:** ruído procedural animado desloca a posição dos vértices no eixo Y. A malha densa permite que o deslocamento apareça suavemente.
2. **Reflexos:** normal procedural animada perturba a normal da superfície; `Smoothness` alto deixa o brilho especular da luz mais nítido.
3. **Cáusticas:** `Voronoi` animado produz manchas e linhas luminosas; potência e intensidade controlam o contraste e o brilho.
4. **Refração:** `Scene Color` amostra a imagem atrás da superfície com UV deslocado por ruído, simulando a deformação dos objetos submersos.
5. **Espuma:** a diferença entre profundidade da cena e profundidade da água destaca interseções; um limiar aplicado à altura das ondas destaca as cristas. As duas máscaras são combinadas antes da composição.

## Ajustes rápidos no material

- Mar mais agitado: aumente `_WaveHeight` ou `_WaveSpeed`.
- Mais espuma nas margens: aumente `_IntersectionFoamDepth`; mais espuma nas cristas: reduza `_WaveFoamThreshold`.
- Menos distorção: reduza `_RefractionStrength`.
- Cáusticas mais fortes: aumente `_CausticsIntensity`.
- Mudar a cor da água: ajuste `_ShallowColor` e `_DeepColor`.

Para Scene Color e Scene Depth funcionarem, o URP Asset em uso precisa ter `Depth Texture` e `Opaque Texture` habilitados.
