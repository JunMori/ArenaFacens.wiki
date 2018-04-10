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