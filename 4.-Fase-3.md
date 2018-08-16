# Luz, Câmera e Curvas

Para esta fase, os requisitos envolvem a adição de mais dois objetos a cena, câmera em pelo menos dois pontos diferentes, implementação de curva em cena e modelo de iluminação e tonalização _Phong_.

Dessa forma:
* Os dois novos objetos são: _R2D2_ e a Nave _Falcon_ ("_r2-d2.obj_" e "_falcon.obj_") e estes receberam a implementação de curvas, como solicitado. As curvas são mostradas em cores diferentes para cada objeto;
* A câmera possui três estados (passa de um a outro em forma de ciclo) que podem ser alterados ao apertar o botão "_Espaço_" do teclado;
* O _Modelo Phong_ foi utilizado em dois objetos já presentes na fase dois (_Darth Vader_ e _Death Star_) cada um com valores diferentes (cores, incidência e outros...).

Nessa nova fase, houveram diversas adaptações próprias e de fontes externas (**referenciadas no começo do documento load.html**) entre elas, foram retirados recursos adicionais da fase anterior (**Fase 2**: <https://github.com/carolineap/CG2018/wiki/Fase-2>) como a _Range Bar_ e Botões para definir escalas dos objetos atualmente "_iluminados_".

Outro ponto importante a citar é a remoção de efeitos de iluminação feitas com **_Three.js_** para melhor visualização do que foi implementado pelos alunos. A única iluminação remanescente usando a biblioteca é a de ambiente para poder visualizar os objetos em movimento pelas curvas (que estarão levemente apagados, ainda que visíveis).

**Obs.:** Novamente, foi utilizada a biblioteca **_Three.js_** em diversas partes da implementação. No entanto, como solicitado, o Modelo _Phong_ foi implementado no _shader_ próprio do projeto diretamente nos _vertex_ e _fragment shaders_ utilizados no Mesh para carregar objetos na cena.