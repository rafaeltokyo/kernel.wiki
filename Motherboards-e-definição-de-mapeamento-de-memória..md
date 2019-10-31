Essa primeira parte do tutorial vamos falar sobre chipset e mapeamento de memória em sistemas modernos de kernel.
<br>Desenhei um diagrama explicando como a arquitetura Intel trabalha:

![](https://lh3.googleusercontent.com/xAVcrkNnzxmuCZbTNzkEUPsPHrx_REASQ8_OLBm6X-VE7M9U1J94OnQorCDBsUXNmFcKT6ASjaKNVU8MJFDk=w3360-h1728-rw)


Lembre que o processador não sabe com oque está conectado e se preocupa com as seguintes coisas:<br>
1. Espaço de endereço em memória
2. Espaço de endereço IO
3. Interrupções.

Em uma placa-mãe o interpretador(gateway) é o Side-Bus que o conecta na ponta norte. Sempre que há necessidade do CPU gravar memória é com o Side-bus que ele fala.<br>
Ele usa alguns pinos para transmitir o endereço de memória física para ser gravado ou lido.<br>
Levando o Intel Core 2 QX6600 como referência, possui 33 pinos para transmitir endereço de memória( portanto existem ˆ2ˆ33 locais de memória) e 64 pinos para transmissão de dados(para que os dados sejam transmitidos em 64bits ou 8 bytes) 
Isso permite que a CPU endereça fisicamente 64 gigabytes de memória(ˆ2ˆ33 locais * 8 bytes).<br>
De fato que a maioria de solicitação de memória é roteada para a RAM pela ponte norte, mas existem outros endereços físicos que são usados para IO(placa de vídeo/Flash BIOS/etc..)<br>
Quando é solicitado memória física como é decidido para onde enviar ?<br>
Existe um mapa de memória que define o roteiro da solicitação.<br>
O mapeamento longe dos módulos RAM causa um furo clássico entre 640KB e 1MB.<br>
