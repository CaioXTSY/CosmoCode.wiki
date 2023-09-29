# Tratamento de Erros - Suas Aplicações no Código

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/error.jpg">
</div> <br>

Nesta seção será feita uma apresentação dos tratamentos de erros espalhados pelo código. A partir de funções da própria linguagem, Java neste caso, podemos prevenir erros ocasionados de maneira intencional ou não, provendo ao usuário o que ocorreu de errado, seja uma entrada inesperada ou um valor impossível.

---
# IllegalArgumentException 🚫

~~~IllegalArgumentException.java
public SistemaSolar(String nome, Galaxia galaxia) {
        if (nome == null || nome.trim().isEmpty()) {
            throw new IllegalArgumentException("Name of the solar system cannot be null or empty.");
        }
        
        if (galaxia == null) {
            throw new IllegalArgumentException("Galaxy cannot be null.");
        }
~~~

- Esta exceção busca informar o usuário, por meio de uma mensagem, da impossibilidade de realizar uma entrada inválida em alguma seção do código que requer um valor específico de entrada. Em nosso código ela é utilizada nos métodos de recebimento de valores para os atributos/métodos:

|atributo/método|classe|descrição|
|--------|------|---------|
|nome|CorpoCeleste/Galaxia/SistemaSolar|o atributo nome não pode ter valor nulo/vazio|
|massa|CorpoCeleste|o atributo não pode ter um valor menor ou igual a 0|
|idade|CorpoCeleste|o atributo não pode ter um valor menor que 0|
|raio|Estrela/Planeta/Lua|o atributo não pode ter um valor menor ou igual a 0|
|temperatura|Estrela|o atributo não pode ter um valor menor ou igual a 0|
|tipoDeEstrela|Estrela|o atributo tipoDeEstrela não pode ser valor nulo|
|sistemaSolar|Estrela|o atributo sistemaSolar não pode ser nulo|
|distanciaAoSol|Planeta|o atributo não pode ter um valor menor ou igual a 0|
|numeroDeLuas|Planeta|o atributo não pode ter um valor menor que 0|
|estrelaOrbitada|Planeta|o atributo estrelaOrbitada não pode ser nulo|
|planeta|Lua|o atributo planeta não pode ser nulo|
|galaxia|SistemaSolar|o atributo galaxia não pode ser nulo|
|adicionarLua()/removerLua()|Planeta|lua não pode ser nulo|
|adicionarPlaneta()/removerPlaneta()|Estrela|planeta não pode ser nulo|
|adicionarSistemaSolar()/removerSistemaSolar()|Galaxia|sistemaSolar não pode ser nulo|
|adicionarEstrela()/removerEstrela()|SistemaSolar|estrela não pode ser nulo|

---
# InputMismatchException ≠

~~~InputMismatchException.java
catch (InputMismatchException e) {
                System.out.println("\nInvalid input. Please enter a number.");
}
~~~

- Esta exceção é utilizada para impedir entradas inválidas do usuário quando requisitado. Neste caso, a função __InputMismatchException__, é utilizada no menu __Cosmos__, para impedir o usuário de inserir letras ou caracteres inválidos nas opções do menu, que são todas numéricas. Evitando assim a quebra do código.

---
# Exception ❗❗

~~~Exception.java
catch (Exception e) {
                System.out.println("\nAn unexpected error ocurred: " + e.getMessage());
            }
~~~

- __Exception__ é utilizado no menu (__Cosmos__) para que, em casos onde um erro inesperado ocorra, o usuário seja informado do que pode ter acontecido por meio de uma mensagem.