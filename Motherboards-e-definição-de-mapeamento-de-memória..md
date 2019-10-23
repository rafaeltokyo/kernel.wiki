Primeiro vamos analisar o fluxo de trabalho da inicialização da motherboards<br><br>
![](https://manybutfinite.com/img/boot/bootProcess.png)

Após ligar o computador a Motherboards é inicializado o firmware(chipset)



Em um sistema Multi-core, uma CPU é escolhida para ser a BSP (Bootstrap Processor)<br> que vai executar 
todo código de inicialização da BIOS e Kernel, os outros CPU's restantes é chamado de AP(Application Processors)

Mesmo com a evolução da familia Intel os processadores se comportam como o Intel 8086.

A maioria dos registros na CPU possui valores bem definidos após a inicialização<br> incluindo o ponteiro de instruções (EIP), que contém o endereço de memória da instrução que está sendo executada pela CPU.<br>


Embora apenas 1MB pode ser endereçado na inicialização é definido um endereço base oculto é aplicado ao EIP<br>
para que a primeira instrução a ser executada seja o endereço 0xFFFFFFF0(16 bytes antes do final do 4GB e acima do MB) é chamado de Magic Address.


