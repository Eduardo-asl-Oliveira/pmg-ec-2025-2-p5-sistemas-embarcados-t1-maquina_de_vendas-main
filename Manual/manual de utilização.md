
## Instruções de utilização

Esta seção descreve os procedimentos necessários para configurar o hardware, compilar o software e operar a Mini Máquina de Vendas.

1. Configuração do Hardware
A montagem física deve respeitar rigorosamente a pinagem definida no firmware para garantir o funcionamento correto dos sensores e atuadores.

2. Configuração do Software
O firmware foi desenvolvido em C utilizando o framework ESP-IDF (ou ambiente compatível com FreeRTOS e drivers nativos da Espressif), aproveitando o sistema operacional de tempo real (FreeRTOS) para gerenciar tarefas paralelas.

Pré-requisitos
IDE: VS Code com extensão Espressif IDF ou PlatformIO.

Drivers: Certifique-se de que os drivers driver/gpio.h e driver/ledc.h estejam acessíveis no ambiente de compilação.

Ajuste de Parâmetros
Antes de gravar o código, verifique as seguintes definições no início do arquivo main.c para calibrar o sistema conforme sua montagem física:

Preço do Produto: Altere #define PRECO_PRODUTO 3 caso deseje mudar a quantidade de "moedas" necessárias para uma compra.

Sensibilidade do Moedeiro: O parâmetro #define DIST_GATILHO 10.0 define que qualquer objeto detectado a menos de 10cm será contado como uma moeda. Ajuste conforme a profundidade do seu canal de moedas.

Calibração dos Servos:

Ajuste ANG_INICIAL e ANG_FINAL para definir a abertura da porta de liberação.

Ajuste ROT_PARADO (padrão 1500) se os servos de rotação contínua apresentarem movimento mesmo quando deveriam estar parados (drift).

3. Execução e Operação
Após realizar o upload do código para o ESP32, siga o fluxo de operação abaixo para utilizar a máquina:

Inicialização:

Ligue o sistema. O terminal serial (Baud Rate 115200) exibirá a mensagem >> MOEDEIRO ATIVO. Insira 3 moedas para comprar..

Os servomotores se posicionarão automaticamente na posição inicial definida.

Inserção de Créditos:

Insira moedas (ou passe um objeto) pelo sensor ultrassônico.

O sistema detectará a passagem ([Sensor] Objeto passando...) e, ao confirmar a queda, incrementará o saldo ($$$ DEPÓSITO CONFIRMADO!).

O display (ou monitor serial) mostrará o saldo atual. É necessário inserir o valor total definido (padrão: 3 fichas) para liberar a compra.

Seleção do Produto:

Pressione um dos 4 botões correspondentes ao produto desejado.

Se houver saldo: O sistema exibirá >>> VENDA APROVADA!, descontará o valor e acionará o servomotor específico do canal selecionado.

Se não houver saldo: O sistema informará [X] SALDO INSUFICIENTE! e mostrará quanto falta para completar a compra.

Monitoramento:

Utilize o Monitor Serial para acompanhar logs de depuração em tempo real, verificar a distância lida pelo sensor e confirmar se os botões estão respondendo adequadamente.