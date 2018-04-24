# CharacterCommands
Esse script possui as principais funções para programar o comportamento do jogador.

## GetVision

**public static List<Transform> GetVision(Transform playerTransform, int m_vision, LayerMask m_detectable)**

A função GetVision detecta objetos coletáveis no campo de visão e retorna uma lista do tipo Transform com esses objetos.

### Parâmetros
* playerTransform: Recebe uma posição (do player) do tipo Transform.
* m_vision: Recebe um número inteiro para calcular o campo de visão do jogador.
* m_detectable: LayerMask que filtra os objetos detectados pelo campo de visão. O seu valor sempre será o mesmo e já estará configurado na variável "detectable" no script CharacterBehaviours.

### Exemplo de utilização
`CharacterCommands.GetVision(transform, vision, detectable)`

## SetPath

**public static void SetPath(Transform go, Vector2 target, int m_speed)**

Essa função faz a movimentação de um objeto para uma posição específica.

### Parâmetros
* go: Componente Transform do objeto que vai ser movimentado.
* target: Recebe um valor do tipo Vector2 para utilizar como objeto destino .
* m_speed: A velocidade da movimentação.

### Exemplo de utilização
`CharacterCommands.SetPath(transform, foundItems[0].position, speed)`

## CatchFood

**public static void CatchFood(CharacterBehaviours character, GameObject m_food)**

A função CatchFood adiciona um objeto do tipo comida para a lista de comida do jogador, adicionando ponto e diminuindo seu nível de fome.

### Parâmetros
* m_character: Recebe um componente CharacterBehaviours para alterar o seu atributo de Hunger e Score.
* m_food: O objeto comida que o usuário coletou e vai adicionar na lista de comida individual.

### Exemplo de utilização
`CharacterCommands.CatchFood(characterBehaviours, characterBehaviours.FoundItems [0].gameObject)`

## CatchWeapon

**public static void CatchWeapon(CharacterBehaviours m_character, GameObject m_weapon)**

Essa função irá adicionar um objeto do tipo arma para a lista de armas do player, que irá adicionar pontos na sua classificação, porém aumenta seu peso.

### Parâmetros
* m_character: Recebe um componente CharacterBehaviours para alterar o seu atributo de Score.
* m_weapon: O objeto arma que o usuário coletou e vai ser adicionado na lista de armas.

### Exemplo de utilização
`CharacterCommands.CatchFood(characterBehaviours, characterBehaviours.FoundItems [0].gameObject)`

# Character

Esse script contém as principais atributos do jogador como fome, velocidade, vida, lista de objetos que estão em sua visão, assim como seus métodos de get e set respectivos.

## Variáveis
* hunger: O nível de fome do jogador.
* sanity: O nível de sanidade.
* health: Os pontos de vida.
* vision: O valor do raio da visão do jogador.
* speed: A velocidade de movimentação do personagem.
* attack: A força de ataque do jogador.
* score: A pontuação do jogador que aumenta ao coletar armas e comidas. 
* playerName: Nome que aparecerá durante a cena do jogo.

# CharacterBehaviours
O script CharacterBehaviours herda atributos e métodos da classe Character e possui as listas de comida e arma que irão guardar os itens coletados pelo jogador, bem como os métodos de get e set para acessar essas variáveis.

## Variáveis
* foodList: A lista de comida que será preenchida ao coletar comida e usar o método CatchFood.
* weaponList: A lista de arma que será preenchida e armazena as armas por meio da utilização do método CatchWeapon.



