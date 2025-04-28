# Driver
## Motivo de escolha e informações gerais

Atualmente o driver que será utilizado será o **L298N**, como [definido pela matéria](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/PI-7/Materiais.pdf). É possível encontrar mais informações sobre seu funcionamento em seu [datasheet](https://www.st.com/resource/en/datasheet/l298.pdf), nele conseguimos reunir algumas informações relevantes, por exemplo:

## Especificações

* Tensão de Operação: 4.5 V~46 V
* Controle de 2 motores DC ou 1 motor de passo
* Corrente de Operação máxima: 2 A por canal ou 4 A total.
* Tensão lógica: 4.5 V ~7 V
* Corrente lógica: 0~36 mA
* Limites de Temperatura: -20 a +135 °C
* Potência Máxima: 25 W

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

# Regulador de tensão

## Motivo de escolha e informações gerais
O regulador utilizado será o **L7805CV**, como quase [definido pela matéria](https://github.com/YujiKF/PMR3420-RoboParalelo/blob/main/Documentos/Materiais.pdf), é dito ser um 7805, mas existem diversas fabricantes que fazem esse regulador, no caso, optamos pela STMicroeletronics, porque é mais fácil de encontrar aqui no Brasil, além de suportar um pouco mais de corrente, cerca de 1.5A, diferente dos 1A dos outros reguladores, além disso, seu coeficiente de temperatura de junção-ambiente é o menor de todos (empatando apenas com a UsinaInfo). 

| Local de compra  | Fabricante |  Coeficiente de temperatura junção-ambiente $(R_θJA)$|
| ------------- | ------------- | ------------- |
| UsinaInfo  | [National Semiconductor](https://datasheet.octopart.com/LM7805CT-NOPB-Texas-Instruments-datasheet-7273848.pdf)  | 50°C/W |
| MakerHero | [FairChild Semiconductor](https://www.makerhero.com/img/files/download/LM78XX-Datasheet.pdf) | 65°C/W |
| Robocore | [ON Semiconductor](https://d229kd5ey79jzj.cloudfront.net/436/MC7800-D.PDF)  | 65°C/W |
| MultComercial | [STMicroelectronics](https://br.mouser.com/datasheet/2/389/l78-1849632.pdf)  | 50°C/W |

Esse regulador será utilizado para baixar a tensão de 12V que virá da fonte de alimentação para 5V, que é a tensão que o driver precisa, além disso também será responsável por alimentar o microcontrolador PIC. 

## Especificações

* Tensão de Operação Máxima: 35V
* Corrente máxima: 1.5A
* Limites de Temperatura: -0 a +125 °C
* Coeficiente de temperatura junção-ambiente $(R_θJA)$: 50°C/W

## Funcionamento dos pinos

![image](https://github.com/user-attachments/assets/39077657-ce9b-47b7-93a6-c493ee83115d)

* Input: É onde a tensão que queremos que seja regulada entra, no nosso caso, a tensão da fonte de alimentação

* GND: É o terra do regulador, deve ser conectado com todos os GNDs da placa.

* Output: É a saída da tensão que foi regulada, no nosso caso, é 5V. (Repare que o final do nome do regulador induz isso, LM78*05*.)

# Diodo 
## Motivo de escolha e informações gerais

São os diodos numerados de D1 a D4 na imagem a seguir, como é possível observar, são [diodos de _flyback_](https://en.wikipedia.org/wiki/Flyback_diode), isto é, quando o motor para ou muda de direção muito rapidamente, ele gera uma força eletromotriz reversa que pode danificar os transistores da ponte, portanto, existem duas opções de diodos que podemos utilizar: diodos Ultra Rápidos ou diodos Schottky, é necessário que eles tenham um tempo de recuperação reversa baixo pois precisam comutar várias vezes, conforme a frequência da PWM enviada ao motor (que deve estar na casa dos milhares de Hertz), conforme o _datasheet_ eles devem ter tempo de recuperação reversa menor que 200 nano segundos. Com isso em mente, encontrei essas duas opções:

| Local de compra  | Fabricante |  Modelo |  Tempo de recuperação |   
| ------------- | ------------- | ------------- | ------------- |
| [Ryndack Componentes](https://www.ryndackcomponentes.com.br/1n5822-diodo-retificador-schottky-3a-40v.html) | [STMicroeletronics](https://br.mouser.com/datasheet/2/389/1n5822-1848813.pdf) | 1N5822 | ???? |
| [MultComercial](https://www.multcomercial.com.br/diodo-retificador-ultra-rapido-uf5408-3a-1000v-do-201ada-dc.html) | [Vishay](https://www.vishay.com/docs/88756/uf5400.pdf)  | UF5408 | 75ns |
| [MultComercial](https://www.multcomercial.com.br/diodo-retificador-1n5817-20v-1a-dc.html) | [STMicroeletronics](https://br.mouser.com/datasheet/2/389/1n5817-1848842.pdf)  | 1N5817 | ???? |

OBS: Não encontrei o tempo de nenhum dos Schottky mas eles com certeza atendem a necessidade, o próprio _datasheet_ do _Driver_ recomenda esse tipo de diodo justamente pelo tempo de recuperação ser suficiente. 

OBS 2: Conversei com o Jun e ele me recomendou esse diodo, por ter na descrição do _datasheet_ dele _"[...] suited for [...], free wheeling [...]"_

![image](https://github.com/user-attachments/assets/4a7837a8-bfdb-46d6-933d-1b83ef76a604)

Portanto, vamos usar o **diodo Schottky 1N581**7, porque atende os requisitos, é fácil de achar e barato.

## Especificações necessárias

* Tensão de Operação Máxima: 12V
* Corrente máxima: 3A
* Tempo de recuperação reversa: < 200ns (essa especificação o Jun falou que não é válida e a gente deveria achar algum com tempo menor que 1ns)
