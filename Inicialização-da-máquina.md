Nesse tópico vamos falar sobre Inicialização da maquina


![](https://firebasestorage.googleapis.com/v0/b/mocalabs-d71d5.appspot.com/o/bootProcess.png?alt=media&token=a2f80316-5785-41ea-9aac-8d2192ba9ffb)

Na imagem a cima você tem um gráfico explicando.

Em um sistema multicore é escolha uma CPU para ser o BSP(Bootstrap Processor) os demais são definidos de AP (Application Processor) é mantido esse estado parado até que o kernel seja carregado. <br>
o interessante que mesmo com a evolução dos processadores eles tem a mesma característica do Intel 8086 - 1978 original.

Todos os registro do CPU são bem definidos após a inicialização incluindo o EIP(Instruction Pointer) que contém de memória de instrução.
A intel tem um hack que embora que apenas 1MB possa ser endereçado na inicialização, um endereço oculto( deslocamento ) é aplicado ao EIP para que o primeiro endereço seja 0xFFFFFFF0 (16 bytes antes do final de 4 GB de memória e bem acima de um megabyte), esse endereço é chamador de vetor de redefinição.<br><br>

A placa-mãe garante que a instrução no vetor de redefinição seja um salto para o local da memória mapeada para o ponto de entrada do BIOS. Esse salto limpa o endereço base oculto presente na inicialização, isso tudo graças o mapeamento de memória do chipset.
Exemplo das regiões da memória:<br><br>
![](https://firebasestorage.googleapis.com/v0/b/mocalabs-d71d5.appspot.com/o/bootMemoryRegions.png?alt=media&token=10bdcdc4-6381-44fe-a72d-41753437e9db)