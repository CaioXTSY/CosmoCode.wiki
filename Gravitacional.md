# Interface Gravitacional 

<br>
<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/gravit.png">
</div> <br>

- A interface Gravitacional quando implementada nas classes Estrela, Planeta e lua, permite a realização de cálculos para a verificação da força gravitacional entre dois corpos celestes distintos, nesta classe ocorre somente a declaração do método, sendo suas especificidades realizadas em cada uma das classes que a implementam.

### Código
~~~Gravitacional.java
public interface Gravitacional {
    double calcularForcaGravitacional(CorpoCeleste outroCorpo);
}
~~~