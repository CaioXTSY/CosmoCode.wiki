# Classe CorpoCeleste

classDiagram
    CorpoCeleste
    CorpoCeleste : -String nome
    CorpoCeleste : -double massa
    CorpoCeleste : -double idade
    CorpoCeleste: +calacularDensidade()
    CorpoCeleste: +calacularSuperficie()
   CorpoCeleste: +calacularGravidade()
   CorpoCeleste: +calacularVolume()
   CorpoCeleste: +descricao()

<br>
- A classe CorpoCeleste, é uma classe abstrata que procura diminuir a necessidade de criação de atributos e métodos repetidos em classes diferentes. Em outras palavras, as classes Estrela, Planeta e Lua, utilizam se do nível de abstração desta classe, para receber valores para os atributos, nome, massa e idade, assim como utilizar os métodos definidos nela.