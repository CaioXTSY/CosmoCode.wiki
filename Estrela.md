# Classe Estrela ⭐

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/estrela.png">
</div> <br>

- Estrela é a classe que contém o código para a criação dos objetos tipo estrela, apresentando atributos diversos e métodos que incluem os herdados da superclasse CorpoCeleste.

---
### Atributos

- Além de ter os três atributos da classe CorpoCeleste, a classe estrela ainda apresenta mais cinco atributos para um maior detalhamento na criação deste tipo de objeto. Seus valores são recebidos por meio de getters e atribuídos por meio de setters. Segue o trecho exemplo para o atributo de temperatura.

~~~Estrela.java
    public double getTemperatura() {
        return temperatura;
    }

    public void setTemperatura(double temperatura) {
        if (temperatura <= 0) {
            throw new IllegalArgumentException("Temperature must be positive.");
        }
        this.temperatura = temperatura;
    }
~~~

---
### Métodos

- Utilizando-se dos métodos declarados na superclasse CorpoCeleste, o usuário poderá visualizar informações extras sobre o astro selecionado, neste caso, as Estrelas criadas por ele. Segue o trecho de código para o cálculo do volume de uma estrela.

~~~Estrela.java
    @Override
    public double calcularVolume() {
        return 4/3 * Math.PI * Math.pow(raio, 3); 
    }
~~~

Nota: _@Override_ é utilizado para sobrescrever o método conforme definido na superclasse CorpoCeleste. <br>