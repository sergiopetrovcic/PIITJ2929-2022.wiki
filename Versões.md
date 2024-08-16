Abaixo estão todas as atualizações realizadas durante o projeto.

# Pendências
* Criar scripts, câmeras, avião sobrevoando.

# Versão 0.1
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
* Implementado script Player.sc com movimentação básica (WASD ou setas e _left shift_) juntamente com movimentação do mouse.
