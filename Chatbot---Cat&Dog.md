Esse chatbot não possui muita utilidade, foi criado apenas para aprendizado e diversão 😅. 
Nele você pode escolher se quer ver imagens de cães ou gatos, e também, pode jogar o "é gato ou cachorro?", onde o bot  apresenta uma imagem aleatoriamente e você responde se é gato ou cachorro.

Para começar utilizei o Watson Assistant para criar os diálogos, antes da integração com a API.
No primeiro nó criei um contador através das variaveis de contexto iniciando em zero, para contabilizar os pontos do jogo "é gato ou cachorro?". Ficando assim:
 
`"context": {
    "contador": 0
  }`


