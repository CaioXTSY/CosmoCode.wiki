# Cosmos - O Menu ☰

- Aqui será feita uma apresentação do menu, e o que você poderá está realizando com ele.

---
# Tela Inicial

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/menu.png">
</div> <br>

Na tela inicial, o usuário é apresentado as 5 opções do que deseja fazer com a aplicação:
1. __Adicionar um astro__ - Nesta opção o usuário será levado a outro menu, para escolher o tipo de astro que será criado
2. __Remover um astro__ - Semelhante à opção anterior, outro menu será apresentado ao usuário para escolher o que deve ser removido
3. __Calcular a força gravitacional entre dois astros__ - A partir do método presente nas classes Estrela, Planeta e Lua, o usuário poderá utilizar este método para fazer cálculos da força gravitacional entre 2 astros escolhidos
4. __Ver os detalhes dos astros existentes__ - O usuário poderá escolher qual tipo de astro gostaria de ver detalhes, sendo apresentado então todos os astros daquele tipo
5. __Sair da aplicação__ - Encerra a execução do código

---
# Menu - Adicionar um Astro

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/adicionar.png">
</div> <br>

Esta é a tela de menu quando o usuário seleciona a opção número 1. Nela o usuário é apresentado os tipos astros que podem ser criados. A forma a qual são apresentados indica a ordem hierárquica de existência deles, em outras palavras, deve ser seguida a ordem apresentada a seguir para a inserção de seus astros no universo.

```mermaid
graph LR
A[Galaxia] -->B[Sistema Solar]
    B -->C[Estrela]
    C -->D[Planeta]
    D -->E[Lua]
```

- No caso do usuário tentar criar um objeto fora desta ordem, ele receberá uma mensagem indicando a necessidade de respeitar a ordem hierárquica.

---
# Menu - Remover um Astro

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/remove.png">
</div> <br>

Esta é tela do menu que apresenta as opções para o usuário remover/apagar um astro do universo. Após selecionar qual o tipo que será removido, a lista de objetos daquele tipo será apresentada para o usuário escolher qual quer remover.

__Atenção: Ao remover itens no topo da hierarquia, os itens subsequentes pertencentes a ele serão deletados também.__

---
# Menu - Calcular Força Gravitacional

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/calc.png">
</div> <br>

Primeiro, para utilizar esta função se faz necessário a existência de pelo menos __um planeta__, desta forma se seu universo estiver vazio ou no máximo existirem somente Galáxias, Sistemas Solares e Estrelas está função não poderá ser executada. Mas no caso dela poder ser executada, o usuário poderá escolher dois Corpos Celestes (Planetas ou Luas), para calcular a força gravitacional entre eles.

---
# Menu - Visualizar Astros

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/view.png">
</div> <br>

Para esta função, enquanto o usuário poderá escolher visualizar-lá se o universo estiver vazio, ele será apresentado uma mensagem que indica justamente isso. Em caso contrário, ele é apresentado um menu contendo a lista de astros que podem existir, ao escolher um tipo, todos os astros existentes daquele tipo, terão suas características/detalhes listados para o usuário.

---
# Menu - Sair

<div align="center">
    <img src="https://github.com/NoemyT/CosmoCode_nT/blob/main/imgs/exit.png">
</div> <br>

Ao escolher esta opção a execução da aplicação será encerrada, deve-se notar que ao encerrar a aplicação qualquer objeto gerado durante seu uso será excluído, e para reiniciar sua execução o usuário precisará "rodar" o código novamente.