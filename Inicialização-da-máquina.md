Nesse tópico vamos falar sobre Inicialização da maquina


![](https://firebasestorage.googleapis.com/v0/b/mocalabs-d71d5.appspot.com/o/bootProcess.png?alt=media&token=a2f80316-5785-41ea-9aac-8d2192ba9ffb)

Na imagem a cima você tem um gráfico explicando.

Em um sistema multicore é escolhido uma CPU para ser o BSP(Bootstrap Processor) os demais são definidos de AP (Application Processor) é mantido esse estado parado até que o kernel seja carregado. <br>
o interessante que mesmo com a evolução dos processadores eles tem a mesma característica do Intel 8086 - 1978 original.

Todos os registro do CPU são bem definidos após a inicialização incluindo o EIP(Instruction Pointer) que contém a memória de instrução.
A intel tem um hack embora que apenas 1MB possa ser endereçado na inicialização, um endereço oculto( deslocamento ) é aplicado ao EIP para que o primeiro endereço seja 0xFFFFFFF0 (16 bytes antes do final de 4 GB de memória e bem acima de um megabyte), esse endereço é chamado vetor de redefinição.<br><br>

A placa-mãe garante que a instrução no vetor de redefinição seja um salto para o local da memória mapeada para o ponto de entrada do BIOS. Esse salto limpa o endereço base oculto presente na inicialização, isso tudo graças o mapeamento de memória do chipset.
Exemplo das regiões da memória:<br><br>
![](https://firebasestorage.googleapis.com/v0/b/mocalabs-d71d5.appspot.com/o/bootMemoryRegions.png?alt=media&token=10bdcdc4-6381-44fe-a72d-41753437e9db)
<br>
<br>
<br>
Após inicialização do chipset o processador começa a executar as instruções da BIOS e inicializa o POST( Power-on Self Test ) executando os seguintes testes:
1. Inicia o teste da placa de vídeo, caso haja falha sinaliza com um beep caso contrário renderiza a Logo do fabricante.
2. Inicia a verificação de memória caso haja falha novamente é sinalizado com um beep<br><br>
<p>O POST é um tipo de checklist de verificação do computador se todos os componentes estão ok.</p>

Após finalizar o POST a BIOS começa a corrida para iniciar o Sistema Operacional, procurando a instrução de inicialização do boot, se não houver um boot de inicialização a BIOS irá disparar uma reclamação de "**Non-System Disk or Disk Error.**"
o BIOS agora lê o primeiro setor de 512 bytes (setor zero) do disco rígido que é chamado Master Boot Register(MBR).
Existem 2 componentes no MBR:
1. Um pequeno programa de inicialização do Sistema Operacional.
2. Tabela de partição.

O BIOS não se preocupa com nenhum desses itens acima, simplesmente carrega o MBR no local de memória 0x7c00
Figura representando o desenho do 512 bytes
![](https://manybutfinite.com/img/boot/masterBootRecord.png)
<br><br>

O MBR pode ser um carregador MBR windows, carregadores Linux(LILO/GRUB) ou até mesmo um virus.
A tabela de partição é muito bem definida em uma aréa de 64 bytes com 4 entrada de 16 bytes como é dividido o HD(para que você possa ter vários sistemas operacionais e volumes separados).
Tradicionalmente o MBR da Microsoft examina a tabela de partição, encontra a única partição marcada como ativa, carrega o setor de inicialização para essa partição e executa o código, o setor de inicialização é o primeiro setor da partição, em opocisão ao primeiro setor de todo o disco, caso algo de errado você receberá uma mensagem de "Sistema Operacional ausente" so para deixar claro essa mensagem não vem da BIO e sim do MBR, então cada carregador MBR tem sua tipo de mensagem.

