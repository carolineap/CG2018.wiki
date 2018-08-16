# Fase Final

A Fase final consiste em reunir os conceitos aprendidos nas fase anteriores mais os novos. Assim, os requisitos são:
* Carregar 5 objetos no total, pelo menos
* Dois movimentos, ao menos
* Curva de Bézier
* Texturas (Em um objeto simples e em um .obj)
* Iluminação por Método Phong em Shader Próprio
* Duas posições distintas de câmera
* Interações com usuário
* Objeto Articulado
* Documentação (Esta Wiki)

Sendo os requisitos necessários os explicitados acima, parte foi implementada e já documentada nos artigos das fases anteriores (Podem ser acessadas pelo menu lateral). Sendo estes: Carregamento de objetos (Todas as fases), Curva de Bézier (Fase 3), Iluminação por Phong (Fase 3), Posições distintas da câmera (Todas as fases).

***

**Sobre o que já estava implementado**

* Para o carregamento de objetos, além dos já implementados em fases anteriores, na fase final foram adicionados os objetos Stormtrooper (Objeto .dae localizado na pasta raiz) e uma esfera (objeto simples vindo de Three.js) que representará um planeta e terá textura;
* As curvas de bézier foram ajustadas para que a Nave Falcon e o R2D2 movimentem-se em conjunto;
* Posições de Câmera novas e ajustadas para funcionar com interações.

***

**Sobre as novas implementações**
As movimentações requisitadas foram feitas utilizando a curva de bézier e dois objetos.

As texturas foram utilizadas como requisitado. Desde fases anteriores, têm-se objetos com as texturas já aplicadas dada sua composição. Por exemplo, o objeto Stormtrooper têm a própria textura (em dois formatos: png e jpg).
Além disso, uma das texturas deveria ser aplicada em um objeto simples, assim, o objeto semelhante a esfera (Collada - Three.js) recebeu como textura o map.jpg da pasta OBJ, para que se assemelhe a um planeta.

O objeto articulado é o Stormtrooper e ele faz movimentos de dança enquanto posicionado sobre o planeta, ambos adicionados nessa fase do projeto.

***

**Sobre interação com usuário**
As interações são feitas via teclado e mudam cenário (reposicionando a câmera).

Há dois cenários possíveis e pode-se trocar utilizando a barra de espaço:
* Todo cenário - Visualização de todos objetos
* Foco no planeta com Stormtroopers em cima

Para o primeiro cenário, é possível trocar o foco da câmera apertando:
* Botão "1" - A câmera foca e movê-se com a Nave Falcon
* Botão "2" - A Câmera foca na Estrela da Morte

Ambas funções de foco funcionam também no segundo cenário, pode-se considerar um atalho.

***

Por fim, nesta fase final tentou-se manter os conhecimentos já aplicados juntos aos novos de forma a criar um cenário em que têm-se a Estrela da Morte em rotação no seu próprio eixo, com o Darth Vader em cima enquanto a Nave Falcon com R2D2 fazem um caminho passando pela Estrela, tudo isso acontecendo próximo a um planeta em que 2 Stormroopers estão dançando.