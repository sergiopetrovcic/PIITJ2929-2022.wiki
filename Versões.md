Abaixo estão todas as atualizações realizadas durante o projeto.

# Pendências
* Criar scripts, câmeras, avião sobrevoando.
## Modelos
* Maersk Herrera: alterar pivot do _ruder_.
* Maersk Herrera: alterar pivot do _propeller_.
* Maersk Herrera: alterar pivot dos radares.
* Maersk Herrera: alterar pivot dos botões do painel.
* Maersk Herrera: desatachar trilho da cadeira.
* Maersk Herrera: centralizar base da cadeira no trilho.
* Maersk Herrera: [duplicar casco do navio e inverter normal da cópia](https://polycount.com/discussion/94502/double-normals-3ds-max).

## Scripts
* Alterar movimento do mouse no script **Camera.cs** de _bool_ para _flag_;

# Versão 0.11 - Release date: 
## Modelos
* Importação do modelo 3D do Maersk Herrera (Maersk_Herrera_Standard_v005) no software Unity.
## Script
* Implementado script **PlayerShip.sc** com movimentação básica (W) usando a física.
* Implementado script **Radar.sc** para rotação dos radares.
* Implementado script **Seat.sc** para translação e rotação das cadeiras.
* Implementado script **FitToWaterSurface.sc** para flutuação do navio.
* Alterado script **Player.sc** com remoção do movimentação do mouse.
* Implementado script **Camera.sc** com movimentação do mouse e raytrace do cursor do mouse.
* Implementado script **Hit.sc** que executa por alguns segundos uma função.
* Implementado script **GlobalSettings.sc** que executa a configuração geral do simulador.

# Versão 0.1 - Release date: 2024-08-16
## Modelos
* Criação da planta baixa do Complexo Portuário do Pecém no software Autodesk AutoCAD.
* Criação do modelo 3D do Complexo Portuário do Pecém no software Autodesk 3DS Max.
* Importação do modelo 3D do Complexo Portuário do Pecém no software Unity.
* Importação do modelo 3D do Ship to Shore no software Unity (modelo com 10% dos polígonos originais e texturas comprimidas).
* Criação do modelo 3D dos trilhos do Ship to Shore no software Unity.
* Importação do modelo 3D do Maersk Herrera no software Unity.
* Importação do modelo 3D da Reach Stacker no software Unity.
* Importação do modelo 3D do Terminal Tractor no software Unity.
* Importação de modelos 3D de personagens [City People Lite](https://assetstore.unity.com/packages/3d/characters/city-people-lite-260446).
## Script
* Implementado script [Sun.cs] (https://gist.github.com/paulhayes/54a7aa2ee3cccad4d37bb65977eb19e2) de posição do sol. Alterado o código [light.intensity = Mathf.InverseLerp(-12, 0, angles.x);] para [light.intensity = Mathf.InverseLerp(-12, 0, angles.x) * 200000;].
* Implementado script **Player.sc** com movimentação básica (WASD ou setas e _left shift_) juntamente com movimentação do mouse.
## Interface de usuário
* Implementada interface básica com o mínimo necessário para informar o usuário como se movimentar e sair do simulador.
## Bugs conhecidos
* Material dos personagens não foram importados corretamente (rosa).
* Movimentação do mouse faz o player girar em torno do eixo Z.
* Não há colisores.
* Qualidade dos modelos 3D precisam ser ajustada.
* Objetos não estão sobre influência da física.