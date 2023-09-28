# Classe CorpoCeleste

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/copcel.png">
</div> <br>

- A classe CorpoCeleste, é uma classe abstrata que procura diminuir a necessidade de repetição de atributos e métodos em classes diferentes. Em outras palavras, as classes Estrela, Planeta e Lua, utilizam se do nível de abstração desta classe, para receber valores para os atributos, assim como utilizar os métodos definidos nela.

---
### Atributos

 - Os atributos presentes nesta classe são: nome, idade e massa. Eles são recebidos e definidos com métodos get e set como pode ser visto a seguir o exemplo para o atributo nome.

~~~CorpoCeleste.java
    public String getNome(){
        return nome;
    }

    public void setNome(String nome) {
        if (nome == null || nome.trim().isEmpty()) {
            throw new IllegalArgumentException("The name of the celestial body cannot be null or empty.");
        }
        this.nome = nome;
    }

---
### Métodos

 - Apesar dos métodos serem declarados nesta classe, suas especificidades são feitas nas classes as quais o utilizam, mesmo assim, eles são declarados nesta classe.

~~~CorpoCeleste.java
    public abstract String descricao();

    public abstract double calcularVolume();

    public abstract double calcularSuperficie();

    public abstract double calcularDensidade();

    public abstract double calcularGravidade();