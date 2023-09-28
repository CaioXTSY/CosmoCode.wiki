# Classe Galaxia 🌌

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/gal.png">
</div> <br>

- A classe Galaxia é independente da classe CorpoCeleste, mas ela é necessária para a criação de todos os outros objetos, em outras palavras ela é o topo da hierarquia em nosso universo.

---
### Atributos

 - Os atributos que pertencem à classe Galaxia são nome e uma lista que busca armazenar os sistemas solares que pertencem a esta galaxia, segue o trecho de código ilustrando o método get para o recebimento da lista de sistemas solares.

~~~Galaxia.java
public List<SistemaSolar> getSistemasSolares() {
        return sistemasSolares;
    }
~~~

---
### Métodos

- A classe Galaxia possui três métodos que são eles: __adicionarSistemaSolar__, __removerSistemaSolar__ e __descricao__. Com nomes que ditam com clareza suas funções esses métodos buscam realizar as relações entre essa classe e a classe SistemaSolar, assim como apresentar seus detalhes ao usuário. Segue uma parte do trecho de código com os métodos de adicionar e remover sistemas solares.

~~~Galaxia.java
    public void adicionarSistemaSolar(SistemaSolar sistemaSolar) {
        if (sistemaSolar == null) {
            throw new IllegalArgumentException("Solar system cannot be null.");
        }
        this.sistemasSolares.add(sistemaSolar);
    }

    public void removerSistemaSolar(SistemaSolar sistemaSolar) {
        if (sistemaSolar == null) {
            throw new IllegalArgumentException("Solar system cannot be null.");
        }
        for (Estrela estrela : sistemaSolar.getEstrelas()) {
            for (Planeta planeta : estrela.getPlanetas()) {
                for (CorpoCeleste corpo : planeta.getLuas()) {
                    Lua lua = (Lua) corpo;
                    planeta.removerLua(lua);
                }
                estrela.removerPlaneta(planeta);
            }
            sistemaSolar.removerEstrela(estrela);
        }
        this.sistemasSolares.remove(sistemaSolar);
    }
~~~