# Esteira GENOMAX

A Esteira GENOMAX foi implementada utilizando o Arduino MEGA 2560 e verifica automaticamente se as peças manufaturadas estão vindo pela esteira. Caso não seja detectada nenhuma peça passando pela esteira durante 5 segundo, a esteira para e alerta sobre o ocorrido voltando a funcionar depois que uma peça for colocada no local indicado da esteira.
  
A detecção de peça é feita com um LED apontado para um sensor fotorresistivo. O motor utilizado para mover a esteira é um Motor de Passo Modelo 23LM-C309 em conjunto com um CI Driver ULN2003. A esteira conta com um botão de On/Off e um sinalizador buzzer, além de um Display LCD que mostra o estado atual da esteira ("Em funcionamento" quando a esteira opera normalmente e "Inserir peça!" quando não houve detecção de peça durante 5 segundos).

No final, um Servomotor trabalha como atuador para retirar a peça da esteira, que será movida para o próximo estágio da produção.
  
## Esquemático

O esquemático do projeto encontra-se [aqui](http://www.schematics.com/project/labmic-24474/)

![Esquemático feito no schematics.com](http://i.imgur.com/FVYdR2a.png)

## Imagens do Projeto

![Esteira desligada.](http://i.imgur.com/lSvQV8s.jpg?2)

![Esteira em funcionamento normal.](http://i.imgur.com/ZtodpXN.jpg?2)

![Esteira parada, esperando a peça.](http://i.imgur.com/knXbm8Y.jpg?2)


