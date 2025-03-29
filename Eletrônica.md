# Driver
## Motivo de escolha e informações gerais

Atualmente o driver que será utilizado será o L298N, como [definido pela matéria](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/Materiais.pdf). É possível encontrar mais informações sobre seu funcionamento em seu [datasheet](https://www.st.com/resource/en/datasheet/l298.pdf), nele conseguimos reunir algumas informações relevantes, por exemplo:#

## Especificações

* Tensão de Operação: 4.5 V~46 V
* Controle de 2 motores DC ou 1 motor de passo
* Corrente de Operação máxima: 2 A por canal ou 4 A total.
* Tensão lógica: 4.5 V ~7 V
* Corrente lógica: 0~36 mA
* Limites de Temperatura: -20 a +135 °C
* Potência Máxima: 25 W
* Dimensões: 43 x 43 x 27 mm.

Vale ressaltar que a fonte de alimentação utilizada será uma de **12V@10A**, isto é, estamos dentro das especificações, além disso, é essa a tensão (chamada de Vcc) que será enviada para o funcionamentos do motores.

## Funcionamento dos pinos

![image](https://github.com/user-attachments/assets/22adf812-1963-4941-aa6c-5c9da9022ea8)

* Sense A e B (Pinos 1 e 15): Serve para monitorar a corrente que está indo para carga (é útil para saber se estamos perto do limite de corrente do driver). Usando um resistor entre o pino Sense e o GND, podemos medir a tensão nele e atráves da primeira Lei de Ohm (V = Ri) descobrimos a corrente que está indo para a carga, isso é possível usando um resistor de sentido de corrente, que tem resistência baixa ~~(agindo _quase_ como condutor)~~ e com precisão de resistência alta. Entre o **pino 1 e GND** temos a corrente do **lado A** e entre o **pino 15 e GND** temos a corrente do **lado B**.

* Out A e B (Pinos 2 e 3): Saída da lado A da ponte, é aqui que deve estar conectado o motor do lado A.

* Supply voltage (Pino 4): Entrada da tensão de alimentação (Vcc), no nosso caso é 12V e vem diretamente da fonte de alimentação.

* Input 1 e 2 (Pinos 5 e 7): Controla a direção do motor A e também serve de freio, como a tabela abaixo:

![image](https://github.com/user-attachments/assets/b9b9c4be-a43c-4ac0-8c3b-441da7df1c2d)

* Enable A e B (Pinos 6 e 11): São responsáveis por controlar o lado da ponte H de mesma letra. Enable A em HIGH (5V) faz com que o lado A da ponte esteja ativado, assim como estar em LOW (0V) faz com que esteja desligado, além disso, é possível utilizar uma terceira configuração ao enviar uma onda PWM por esse pino para controlar a velocidade do motor, e o mesmo vale para o Enable B que controla o lado B da ponte. 

* GND (Pino 8): É o terra do driver, é importante lembrar que este deve estar conectado com TODOS os GNDs de todos os circuitos que envolvem o driver.

* Logic voltage (Pino 9): Serve para alimentar o driver L298N, sem essa alimentação lógica (de 5V nesse caso), ele não funciona, por isso precisamos do 7805. Necessário conectar um capacitor de 100nF entre esse pino e o GND para filtro.

* Input 3 e 4 (Pinos 10 e 12): A mesma coisa que os input 1 e 2, mas para o motor B

* Output 3 e 4 (Pinos 13 e 14): Saída da lado B da ponte, é aqui que deve estar conectado o motor do lado B.