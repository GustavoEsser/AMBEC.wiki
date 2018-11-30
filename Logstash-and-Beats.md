Apos termos realizado a instalação do Elasticsearch e do kibana, iremos partir para instalação do agentes o Logstash e o Beats eles ficaram no servidores que deseja monitorar vamos entender a diferença entre os dois componentes abaixo, e você define qual utilizar em seu ambiente. 

# O que é o Logstash ?

O Logstash tem a função básica de receber dados de diferentes fontes, fazer a transformação desses dados (ou não) e então, realizar a inserção no Elasticsearch. As fontes de dados podem ser inputs manuais, logs de sistema operacional (como o "/var/log/messages"), logs de aplicação ou qualquer "outra coisa" que possa ser lida.
# Instalação do Logstash

A instalação do Logstash e bem simples e pode ser realizada através do link abaixo.
```
https://www.elastic.co/downloads/logstash
```

# O que é o Beats  ?
Existem 6 módulos do Beats para diferentes propósitos:

**Filebeat**: Faz a leitura do arquivo da log desejada, enviando-a para o Logstash que fará a inserção no Elasticsearch.

**Metricbeat**: Coleta as métricas do seu servidor (CPU, memória, IO, File system e etc) e os envia para o Elasticsearch.

**Packetbeat**: Faz a coleta de métricas de tráfego de rede e você já deve imaginar para onde ele envia.

**Winlogbeat**: Faz a coleta das logs de eventos da sua infraestrutura Windows (blé).

**Auditbeat**: Realiza um serviço de auditoria, monitorando a atividade dos usuários e processos dos seus servidores Linux (like an auditd).

**Heartbeat**: Verifica a disponibilidade dos seus serviços, através de pings ICPM, TCP, HTTP e etc.

# Instalação do Beats  

A instalação do Beats e bem simples e pode ser realizada através do link abaixo.
```
https://www.elastic.co/downloads/beats
```
Com a ferramenta acima escolhida iremos partir para a instalação do suricata neste caso iremos utilizar o Logstash devido alguns filtros que iremos fazer. Mas para frente abordaremos o uso do Beats.  

Próximo: [Suricata](https://github.com/GustavoEsser/AMBEC/wiki/Suricata)