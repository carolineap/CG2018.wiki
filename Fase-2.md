# Formação e utilização de transformações

Para esta fase, foram requisitados carregamento de dois objetos e aplicação de transformações nos mesmos (uma para cada objeto) e que a construção das matrizes fosse realizada na CPU. Os dois novos objetos encontram-se na pasta OBJ ("vader.obj" e "deathstar-.obj").

A transformação nada mais é do que a aplicação de uma matriz de transformação nos vértices de um objeto. Para cada vértice v, a posição v¹ após a transformação é dada por:  **v¹ = v * T**, em que _T_ é a matriz de transformação.
**Obs.:** Utiliza-se a visualização em três dimensões.

Desta forma, serão abordadas três formas de transformação:

***

* Translação: é a movimentação dos vértices de um objeto pelos eixos sistema de coordenadas usado. A matriz é a seguinte:

 ![translacao](https://1.bp.blogspot.com/-WkOquqawWZM/VGPf8WdGd7I/AAAAAAAAACo/uO3gVYDuJKQ/s1600/Matriz%2Bde%2Btransla%C3%A7%C3%A3o.png)

Nesta matriz:
   * _dx_ é o escalar de movimento no eixo x
   * _dy_ é o escalar de movimento no eixo y
   * _dz_ é o escalar de movimento no eixo z

***

* Escala: aplica efeitos de escala nos vértices utilizando cada eixo. A matriz é a seguinte:

![escala](http://www.c-jump.com/bcc/common/Talk3/Math/Matrices/const_images/applying_scaling.png)

Nesta matriz:
   * _sx_ é o escalar no eixo x
   * _sy_ é o escalar no eixo y
   * _sz_ é o escalar no eixo z
***

* Rotação: é a rotação dos vértices de um objeto em torno de um dos eixos do sistema de coordenadas usado. Neste caso, há uma matriz para cada um dos eixos:

 ![rotacao](http://adessowiki.fee.unicamp.br/media/_xsb/courseIA369O1S2011/dan_6b/EQIMAGE70707_001.png)

O **θ** usado nas funções _sen()_ e _cos()_ das matrizes representa o ângulo utilizado para a rotação.

***

Dada a base acima, tais transformações devem ser aplicadas nos objetos utilizados na fase 2 do projeto.

Para isso, em cada "_vertex shader_"  (linhas 72-193) foram implementadas as matrizes de transformação com diferentes valores para cada objeto. Em seguida, é necessário formar uma matriz resultando multiplicando cada uma das matrizes de transformação na ordem em que serão aplicadas.

Por fim, basta incluir a matriz de transformação nas matrizes que compõem o componente _gl_position_ para que a transformação e posicionamento dos vértices sejam efetuadas corretamente.

## Extras
* O efeito com os botões de escala (anteriormente, aplicados em Porg) estão aplicados na Death Star
* Criada uma _Range Bar_ para definir a escala do objeto Vader

**Obs.:** ambos extras utilizam a biblioteca Three.js como apoio junto a conteúdos fornecidos por HTML (botões e barras)

