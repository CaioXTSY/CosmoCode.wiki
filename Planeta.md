# Classe Planeta 🪐

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/planetas.png">
</div> <br>

- Planeta é a classe que contém o código para a criação dos objetos tipo planeta, apresentando atributos diversos e métodos que incluem os herdados da superclasse CorpoCeleste, esta é a 4ª classe na hierarquia de nosso universo.

---
### Atributos

- Além de ter os três atributos da classe CorpoCeleste, a classe planeta ainda apresenta mais cinco atributos para um maior detalhamento na criação deste tipo de objeto. Seus valores são recebidos por meio de getters e atribuidos por meio de setters. Segue o trecho exemplo para o atributo de numeroDeLuas.

~~~Planeta.java
    public int getNumeroDeLuas() {
        return numeroDeLuas;
    }

    public void setNumeroDeLuas(int numeroDeLuas) {
        if (numeroDeLuas < 0) {
            throw new IllegalArgumentException("Number of moons cannot be negative.");
        }
        this.numeroDeLuas = numeroDeLuas;
    }
~~~

---
### Métodos

- Utilizando-se dos métodos declarados na superclasse CorpoCeleste, o usuário poderá visualizar informações extras sobre o astro selecionado, neste caso, os Planetas criados por ele. Segue o trecho de código para o método de adicionar e remover luas.

~~~Planeta.java
    public void adicionarLua(CorpoCeleste lua) {
        if (lua == null) {
            throw new IllegalArgumentException("Moon cannot be null.");
        }
        this.luas.add(lua);
    }

    public void removerLua(CorpoCeleste lua) {
        if (lua == null) {
            throw new IllegalArgumentException("Moon cannot be null.");
        }
        this.luas.remove(lua);
    }
~~~
