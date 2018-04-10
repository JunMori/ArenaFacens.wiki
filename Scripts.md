# CharacterCommands
Utilizar as funções dessa classe para programar o comportamento do jogador.

## GetVision

A função GetVision detecta objetos coletáveis no campo de visão e retorna uma lista do tipo Transform com esses objetos.

### Parâmetros
* playerTransform: Recebe uma posição (do player) do tipo Transform.
* m_vision: Recebe um número inteiro para calcular o campo de visão do jogador.
* m_detectable: LayerMask que filtra os objetos detectados pelo campo de visão. O seu valor sempre será o mesmo e já estará configurado na variável "detectable" no script CharacterBehaviours.

### Exemplo de utilização
`CharacterCommands.GetVision(transform, vision, detectable)`