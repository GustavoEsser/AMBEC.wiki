Apos termos realizado a instalação do Logstash, iremos partir para instalação do Suricata.

# O que é o Suricata ?
O Suricata e uma ferramenta de software livre, um mecanismo de IDS que usa conjuntos de regras para monitorar o tráfego de rede e dispara alertas sempre que ocorrerem eventos suspeitos. O Suricata oferece um mecanismo de vários segmentos, o que significa que ele pode realizar análise de tráfego de rede com mais velocidade e eficiência. 

# Instalação Suricata

> Outros métodos de instalação, visite http://suricata.readthedocs.io/en/latest/install.html

Execute os seguintes comandos:

```
sudo add-apt-repository ppa:oisf/suricata-stable
sudo apt-get update
sudo sudo apt-get install suricata
```
Para verificar a instalação, execute o comando ```
suricata -h ```
para ver a lista completa de comandos.

# Baixar o conjunto de regras de Ameaças Emergentes

Nesse estágio, não temos nenhuma regra para o Suricata executar. Você pode criar suas próprias regras se há ameaças específicas à sua rede que você deseja detectar ou você também pode usar desenvolvido conjuntos de regras de um número de provedores, como ameaças emergentes ou regras VRT Snort. Usamos o conjunto de regras Ameaças Emergentes livremente acessível aqui.

Baixe o conjunto de regras e as copie para o diretório:

```
wget http://rules.emergingthreats.net/open/suricata/emerging.rules.tar.gz
tar zxf emerging.rules.tar.gz
sudo cp -r rules /etc/suricata/
```
Para verificar os alertas resultantes, leia o arquivo fast.log:

```
tail -f /var/log/suricata/fast.log
```
# Criar uma dashboard no Kibana
Neste artigo, nós fornecemos um painel de exemplo para exibir detalhes e tendências em seus alertas.

1. Baixe o arquivo do painel [aqui](https://aka.ms/networkwatchersuricatadashboard) , o arquivo de visualização [aqui](https://aka.ms/networkwatchersuricatavisualization) e o arquivo de pesquisa [aqui](https://aka.ms/networkwatchersuricatasavedsearch).

2. Na guia Management (Gerenciamento) do Kibana, navegue até Saved Objects (Objetos Salvos) e importe todos os três arquivos. Em seguida, na guia Painel, você pode abrir e carregar o painel de exemplo.
Você também pode criar suas próprias visualizações e painéis personalizados para métricas de seu próprio interesse.

![1](https://i1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/figure2_zpss2gsgqu1.png) 

Com a etapa acima realizada iremos partir para a instalação do Wazuh que e uma ferramenta que realizara toda a integração entre OpenSCAP e o OSSEC.

Próximo: [Wazuh and OpenSCAP](https://github.com/GustavoEsser/AMBEC/wiki/Wazuh-and-OpenSCAP)

