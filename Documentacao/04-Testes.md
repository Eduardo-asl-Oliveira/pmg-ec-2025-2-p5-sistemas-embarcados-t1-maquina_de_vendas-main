# Testes do Projeto

Os testes foram realizados para validar o fluxo completo de compra:


Inserção e Seleção: O usuário insere as moedas; o sensor ultrassônico detecta a passagem e incrementa o saldo no terminal/display.


Verificação: Ao pressionar o botão, o Arduino/ESP32 verifica se saldo_global >= PRECO_PRODUTO.
+1


Liberação: Se validado, o servo motor gira (360 graus ou ângulo fixo) liberando a lata ou salgadinho.
+2

Limitações Encontradas:

Foi identificada uma dificuldade com os servomotores comprados: eles giram apenas 360 graus contínuos, o que impossibilitou o uso de uma mola helicoidal da maneira convencional inicialmente planejada, exigindo adaptação na lógica de tempo de giro.

A estrutura de papelão mostrou-se frágil para suportar o peso e a mecânica repetitiva.