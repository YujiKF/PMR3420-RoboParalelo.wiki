# Informações gerais

É responsável por mostrar como serão feitas as conexões na nossa placa, que posteriormente será feita na PCB, sua primeira versão está assim:

![image](https://github.com/user-attachments/assets/7ff90c26-aacb-4f6f-b3e0-1a2c47fe07ac)

# Conexões do driver

Os pinos input 1 (pino 5) e 4 (pino 12) assim como os pinos input 2 (pino 7) e 3 (pino 10), estão conectados entre si, conforme [instruções do datasheet](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/Datasheets/l298.pdf) para deixá-lo em paralelo, com o objetivo de dobrar a corrente que pode passar no motor. O mesmo vale para o Enable A (pino 6) e Enable B (pino 11).

![image](https://github.com/user-attachments/assets/f05491a0-2d73-4546-bd3b-ac45ef67d8d3)

O Enable está conectado a PWM1 (pino 18 do header J1), pois é nesse pino que deve ser enviada uma PWM para controlar a velocidade do motor, enquanto isso o Input 1 está conectado ao DIR 1 (pino 20 do header J1) para controlar a direção, da mesma forma que o Input 2 está conectado PWM2 (pino 22 do header J1).

Eu fiz essa conexões do driver de forma temporária, eu **acho** que faz mais sentido dessa forma porque eu prefiro continuar enviando a PWM pelo Enable e usar a outra PWM como se fosse um GPIO (alternando o duty cycle de 100% para 0%, isso se a gente não puder só fazer ele virar um GPIO mesmo) para controlar a direção junto com o DIR1 (que vem do PIC). Tem uma [issue aberta](https://github.com/YujiKF/PMR3420-RoboParalelo/issues/3#issuecomment-2788066575) discutindo isso.

# Conexões do regulador
![image](https://github.com/user-attachments/assets/34b435e0-0d47-4a03-803e-75dcc1694718)


O Input (pino 1) do regulador está conectado ao header J2 pois é de onde vem a fonte de alimentação e ao VS (pino 4 do driver) para alimentar os motores. O GND está conectado ao GND da placa, além disso, entre este pino e os dois outros pinos do regulador estão conectados capacitores para filtrar a tensão que chega e entra no componente. Já o Output (pino 3) está conectado ao VSS (pino 9 do driver) para alimentar a lógica do driver e aos pinos 13 e 14 do header J1 para alimentar o microcontrolador PIC. 

# Conexões do header J1

Será utilizado o exato mesmo header da placa de Microcontroladores (PMR3406), será conectado a esta mesma placa através de um cabo flat fêmea-fêmea de 26 vias. Suas conexões são conforme o [exigido pela matéria](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/PI-7/Conexoes%20PI-7%202025.pdf):

![image](https://github.com/user-attachments/assets/309d09c3-9ed6-4f4b-92c5-2463db0ce58b)

# Conexões do header J2

[Conector KK macho](https://www.baudaeletronica.com.br/produto/conector-kk-macho-25mm-2-vias.html) onde será conectado o cabo KK fêmea (para isso é necessário crimpar o [terminal KK fêmea](https://www.ryndackcomponentes.com.br/terminal-para-alojamento-kk-2-5mm.html) no cabo e encaixar dentro do [alojamento](https://www.ryndackcomponentes.com.br/conector-alojamento-2-vias-kk-2-54mm.html)) que virá da fonte de alimentação, apenas 12V e GND aqui. 

![image](https://github.com/user-attachments/assets/fcb167ba-3d6d-474d-a6f8-18a7e23c93c4) 



# Conexões do header J3

É o header do motor, o que engloba os dois pinos do motor, assim como os pinos do encoder: seus canais A e B, alimentação e GND. É um pino de 8 vias com seus dois últimos pinos sem conexão. Suas conexões também são conforme o [exigido pela matéria](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/PI-7/Conexoes%20PI-7%202025.pdf):

![image](https://github.com/user-attachments/assets/fd3e5071-5807-47be-9284-be9dc94c0b77)




