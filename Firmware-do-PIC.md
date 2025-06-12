# Comunicação serial

O baudrate é 115200 bps, conforme estabelecido no [ReadME.pdf](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Eletr%C3%B4nica%20%2B%20Controle/Software/ProjetoMPLAB/pid/pidx.X/README.pdf) e serial.c do [ProjetoMPLAB](https://github.com/YujiKF/PMR3420-RoboParalelo/tree/main/Eletr%C3%B4nica%20%2B%20Controle/Software/ProjetoMPLAB)

## How to use

Para estabelecer a comunicação serial, é necessário utilizar o conversor USB serial **vermelho**, com a parte debaixo virada para cima (vide o aviso colado) que é conectado na placa do PIC, enquanto isso é conectado no computador com um cabo mini-USB.

Eu fiz o código para comunicação serial (e conseguir fazer alguns testes) em C, C++ e Python.

### Como compilar as versões em C e C++

#### C++
Para o código em C++, eu utilizei a biblioteca [SeriaLib do Lulu](https://lucidar.me/en/serialib/cross-plateform-rs232-serial-library/), que tem um arquivo .cpp e um .h, que podem ser baixados no final da página _linkada_ anteriormente, se necessário. Para compilar, é necessário deixar os 3 arquivos numa pasta (dois da "biblioteca" e a nosso arquivo _main.cpp_. Com isso, basta abrir o cmd da pasta com os 3 arquivos e digitar:

g++ -o cplus2_serial.exe main.cpp serialib.cpp

depois, para utilizar esse arquivo:

cplus2_serial.exe

#### C
Para o código em C, não utilizei biblioteca nenhuma, portanto, basta digitar no CMD que está com a main.c:

gcc -o c_serial.exe main.c

depois, para utilizar esse arquivo:


c_serial.exe

#### Como interpretar o código em Python

Aqui também utilizei uma biblioteca, a pyserial, portanto é necessário instalar usando o comando:

pip install pyserial

depois, interpretar utilizando:

python main.py


