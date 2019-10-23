# BIOS e Boot <br>
Após inicialização do chipset o processador começa a executar as instruções da BIOS e inicializa o POST( Power-on Self Test ) executando os testes:
1. Inicia o teste da placa de vídeo, caso haja falha sinaliza com um beep caso contrário renderiza a Logo do fabricante.
2. Inicia a verificação de memória caso haja falha novamente é sinalizado com um beep<br><br>
<p>O POST é um tipo de checklist de verificação do computador se todos os componentes estão ok.</p>

Após finalizar o POST a BIOS começa a corrida para iniciar o Sistema Operacional procurando a instrução de inicialização do boot, se não houver um boot de inicialização a BIOS irá disparar uma reclamação de "**Non-System Disk or Disk Error.**"
o BIOS agora lê o primeiro setor de 512 bytes (setor zero) do disco rígido que é chamado Master Boot Register(MBR).
Existem 2 componentes no MBR:
1. Um pequeno programa de inicialização do Sistema Operacional.
2. Tabela de partição.

O BIOS não se preocupa com nenhum desses itens acima, simplesmente carrega o MBR no local de memória 0x7c00
Figura representando o desenho do 512 bytes
![](https://manybutfinite.com/img/boot/masterBootRecord.png)