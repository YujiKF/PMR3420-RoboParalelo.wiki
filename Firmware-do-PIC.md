# Comunicação serial

O baudrate é 115200 bps, conforme estabelecido no [ReadME.pdf](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Eletr%C3%B4nica%20%2B%20Controle/Software/ProjetoMPLAB/pid/pidx.X/README.pdf) e serial.c do [ProjetoMPLAB](https://github.com/YujiKF/PMR3420-RoboParalelo/tree/main/Eletr%C3%B4nica%20%2B%20Controle/Software/ProjetoMPLAB)

## How to use

Para estabelecer a comunicação serial, é necessário utilizar o conversor USB serial **vermelho**, com a parte debaixo virada para cima (vide o aviso colado) ou conversor serial USB serial **preto**, que é conectado na placa do PIC, enquanto isso é conectado no computador com um cabo mini-USB. Também é necessário:

- Definir Application Baud Rate como 115200 bps no Bootloader AN1310.

![Image](https://github.com/user-attachments/assets/70b3cd0b-fd07-4504-b9c3-1e98e71f96e8)

- Definir espaçamento de pelo menos X (a ser encontrado) milissegundos entre cada caractere enviado.

- Utilizar qualquer Terminal Serial, como o [Putty](https://www.putty.org/), [RealTerm](https://sourceforge.net/projects/realterm/) ou do Arduino IDE. *OU* um dos [códigos dessa pasta](https://github.com/YujiKF/PMR3420-RoboParalelo/tree/main/Eletr%C3%B4nica%20%2B%20Controle/Software/SerialPI7), sendo que é *NECESSÁRIO* alterar o código para o espaçamento entre caracteres correto e para a porta COM correta, além disso, é explicado logo a baixo como utilizá-los.

## Como utilizar os códigos, para uma alternativa ao método de Terminal Serial

### Versão em C++
Para o código em C++, eu utilizei a biblioteca [SeriaLib do Lulu](https://lucidar.me/en/serialib/cross-plateform-rs232-serial-library/), que tem um arquivo .cpp e um .h, que podem ser baixados no final da página _linkada_ anteriormente, se necessário. Para compilar, é necessário deixar os 3 arquivos numa pasta (dois da "biblioteca" e a nosso arquivo _main.cpp_. Com isso, basta abrir o cmd da pasta com os 3 arquivos e digitar:

> g++ -o cplus2_serial.exe main.cpp serialib.cpp

depois, para utilizar esse arquivo:

> cplus2_serial.exe

### Versão em C
Para o código em C, não utilizei biblioteca nenhuma, portanto, basta digitar no CMD que está com a main.c:

> gcc -o c_serial.exe main.c

depois, para utilizar esse arquivo:

> c_serial.exe

### Versão em Python

Aqui também utilizei uma biblioteca, a pyserial, portanto é necessário instalar usando o comando:

> pip install pyserial

depois, interpretar utilizando:

> python main.py
