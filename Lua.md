# Classe Lua 🌕

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/lua.png">
</div> <br>

- A classe Lua é a última em nossa hierarquia universal, em outras palavras ela só pode ser utilizada se já existirem planetas no espaço. Utilizando atributos e métodos da superclasse CorpoCeleste, A classe Lua vem de maneira fechar a nossa sandbox quanto a tipos de objetos existentes.

---
### Atributos

- A classe Lua adiciona mais dois atributos além dos três da superclasse, sendo eles, o atributo para receber o valor do raio, e a qual planeta ela orbita. Eles são recebidos com getters e definidos com setters. Segue o código para a atribuição a um planeta.

~~~Lua.java
    public Planeta getPlaneta() {
        return planeta;
    }

    public void setPlaneta(Planeta planeta) {
        if (planeta == null) {
            throw new IllegalArgumentException("Planet cannot be null.");
        }
        this.planeta = planeta;
    }
~~~

---
### Métodos

- Utilizando-se dos métodos declarados na superclasse CorpoCeleste, o usuário poderá visualizar informações extras sobre o astro selecionado, neste caso, as Luas criadas por ele. Segue o trecho de código para o método descrição das luas.

~~~Lua.java
    @Override
    public String descricao() {
        return "\nThe Moon " + getNome() + ", existent since " + getIdade() + "  years, has a mass of " 
        + getMassa() + " Kgs, its radius is " + getRaio() + " Kms, and it orbits the Planet " + getPlaneta().getNome() + "."
        + "\nExtra Info:" + "\n - Density: " + calcularDensidade() + " g/cm^3"
        + "\n - Volume: " + calcularVolume() + " km^3" + "\n - Surface: " + calcularSuperficie() + " km²"
        + "\n - Gravity: " + calcularGravidade() + " m/s²";
    }
~~~

Nota: _@Override_ é utilizado para sobrescrever o método conforme definido na superclasse CorpoCeleste.