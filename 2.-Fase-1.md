# Visualização de Objeto e utilização de Shaders

O código "load.html" presente na aba "<> Code" utiliza HTML e CSS para estilizar uma página que possa ser visualizada em navegadores WEB.

**Atualização (08/05/2018):** Cada fase possui sua própria pasta, portanto o "load.html" referente a esta fase se encontra na pasta Fase 1.

Para facilitar, o código apresenta comentários explicando passos da criação da cena para visualização.

De forma, simples, os seguintes passos foram realizados:

* HTML e CSS apenas incorporam a página WEB e definem os botões de escala no canto inferior esquerdo
* Para utilizar a "Three.js" e suas funções desejadas, foi utilizada a versão mínima online, uma versão na pasta por segurança e a "OBJ_loader.js" na pasta "three" (Linhas 54 a 56 do código)
* Descrição do vértice e fragmento básicos (Utilizado para muda a cor do objeto carregado)
* Adição de câmera e cena básicas para renderização
* Carregamento de objetos com "THREE.OBJLoader()" (4 objetos disponíveis na pasta OBJ, com instruções em comentário no código)
* Renderização padrão e adaptação ao tamanho da janela
* Eventos como:  
   * Movimentação da câmera por posição de mouse
   * Rotação do objeto em torno do próprio eixo  
   * Mudança de escala com botões  

As implementações ocorrem na ordem explicitada acima e há comentários para auxiliar entendimento das mesmas.
