# Desenvolvimento

O desenvolvimento foi realizado em etapas, começando pela definição da arquitetura mecânica, seguida pela implementação do circuito eletrônico e, finalmente, a lógica de programação.

Desenvolvimento da Aplicação (Firmware)
Interface
A interface do sistema não utilizou um aplicativo móvel (smartphone), mas sim uma interface física embarcada.

Entrada: O usuário interage através de 4 botões físicos conectados aos pinos GPIO 18, 19, 21 e 22 do ESP32 (conforme código).


Saída: Um Display LCD fornece feedback visual, informando mensagens como "Sucesso" ou solicitando a inserção de moedas.
+2

Código
O código foi desenvolvido em C utilizando as bibliotecas do FreeRTOS para o ESP32. A lógica foi estruturada em multitarefa (multithreading):

Task Moedeiro: Uma tarefa roda continuamente (task_monitorar_moedas) lendo um sensor ultrassônico. Quando a distância lida cai abaixo de um limiar (DIST_GATILHO), o sistema interpreta como a passagem de uma moeda e incrementa o saldo_global.

Controle de Servos: Foram implementadas duas lógicas de controle via PWM (ledc driver). Uma para servos de posição (task_mover_angulo) que abrem e fecham uma porta, e outra para servos de rotação contínua (task_mover_continuo) que giram espirais para empurrar o produto.

Gerenciamento de Estado: O app_main verifica constantemente o estado dos botões. Se um botão é pressionado e o saldo_global é maior ou igual ao PRECO_PRODUTO, a venda é autorizada e a tarefa do motor correspondente é criada.

Desenvolvimento do Hardware
Montagem
A estrutura física da máquina foi construída utilizando papelão. Inicialmente, a ideia era utilizar MDF, mas a equipe optou pelo papelão devido ao preço e facilidade de manuseio, embora tenha apresentado fragilidade e acabamento inferior ("feio"). A máquina possui dois canais independentes de liberação, onde os produtos são armazenados e liberados pela ação dos servomotores.
+1

Desenvolvimento do Código (Integração Hardware)
O código faz a ponte direta com o hardware através dos pinos GPIO.

Sensor de Pagamento: Configurado nos pinos 5 (Trigger) e 16 (Echo).

Servomotores: Conectados aos pinos 26, 27, 32 e 33.

Lógica de Pagamento: O sistema define o preço do produto como 3 "fichas". O sensor detecta a inserção física e o código bloqueia novas ações até que o servo termine o movimento (servo_busy).

Comunicação entre Interface e Hardware
A comunicação é interna e direta. O pressionamento dos botões físicos é lido digitalmente pelo ESP32, que consulta a variável de saldo na memória. Se aprovado, o microcontrolador envia sinais PWM para os servomotores. Não houve necessidade de comunicação sem fio (Bluetooth/WiFi) nesta versão do projeto, pois todo o processamento é local.