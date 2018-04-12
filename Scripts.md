# CharacterCommands
Utilizar as funções dessa classe para programar o comportamento do jogador.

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

**public static void CatchFood(CharacterBehaviours character, List<GameObject> m_foodList, GameObject m_food)**

A função CatchFood adiciona um objeto do tipo comida para a lista de comida do jogador, adicionando ponto e diminuindo seu nível de fome.

### Parâmetros
* character: Recebe um componente CharacterBehavirous para alterar o seu atributo de Hunger e Score.
* m_foodList: A lista de comida preenchida pela função GetVision do script Character.
* m_food: O objeto 