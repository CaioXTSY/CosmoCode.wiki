# Classe SistemaSolar 💫

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/sissol.png">
</div> <br>

- A classe SistemaSolar, permite ao usuário adicionar um sistema solar a uma galáxia já existente, utilizando se métodos que o permitem também criar o próximo tipo de astro no nosso universo, as estrelas.

---
### Atributos

- Os atributos desta classe são: nome, galaxia e uma lista para armazenas as estrelas atribuídas a ele. No caso do atributo galaxia, ele recebe o nome da galaxia a qual pertence como valor, para que relações de adição ou remoção sejam respeitadas. Como de costume eles são recebidos e estabelecidos com getters e setters, segue de exemplo a atribuição de uma galáxia ao sistema solar.

~~~SistemaSolar.java
    public Galaxia getGalaxia() {
        return galaxia;
    }

    public void setGalaxia(Galaxia galaxia) {
        if (galaxia == null) {
            throw new IllegalArgumentException("Galaxy cannot be null.");
        }
        this.galaxia = galaxia;
    }
~~~

---
### Métodos

- De maneira semelhante à classe Galaxia, esta classe possui métodos para adicionar e remover estrelas, assim como realizar uma apresentação das características dos sistemas solares. Segue de exemplo o trecho do código para o método de descrição.

~~~SistemaSolar.java
    public String descricao() {
        StringBuilder descricao = new StringBuilder("\nThe Solar System " + nome + " has the following Stars:\n");
        if (estrelas.isEmpty()) {
            descricao.append("\nThere are no Stars in this Solar System!");
        } else {
            for (Estrela estrela : estrelas) {
                descricao.append("- ").append(estrela.getNome()).append("\n");
            }
        }    
        return descricao.toString();
    }
~~~