## VisualVM

O software analisado foi um app que FAZ a conversão de uma valor em dólar para real, que podes ser baixado em: https://app.box.com/s/rf0jh7kv77z8i8ozyy4j

O visualVm é uma ferramenta que integra algumas das ferramentas JDK de linha de comando e oferece recursos de perfil poderosos.As ferramentas de linha de comando que agrupa incluem jstat , JConsole , jstack, jmap e jinfo , que você obtém com sua distribuição JDK padrão. O VisualVM permitirá gerar e analisar dados de heap, rastrear vazamentos de memória, monitorar o coletor de lixo e executar a memória e o perfil de CPU, além de poder navegar e operar em MBeans. Enquanto o VisualVM é executado no JDK6, ele pode monitorar aplicativos criados desde JDK1.4.

## Ambiente e configurações do sistema
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/overView.png)
VisualVM encontra e exibe automaticamente app em Java locais e remoto.
Para cada processo encontrado é exibido informações principais como: PID, Host, Main Class, Arguments
## Monitoramento
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/MonitorCPU.png)
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/MonitorClasses.png)
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/MonitorMemory.png)
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/MonitorThreads.png)

O VisualVM monitora o uso da CPU da aplicação Java, uso da memória, principais classes e threads.

## Visualização Threads
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/Threads.png)
O visualVm permite visualizar Todos os threads executados em um processo Java em uma ordem cronológica do tempo.

## Desempenho de perfil da aplicação
![](https://github.com/keslleylima/ls2017/blob/master/visualvm/ProfilerMemory.png)
VisualVM fornece recursos básicos de perfil para analisar o desempenho das aplicações baseado na CPU e memória.

