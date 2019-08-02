Apos termos realizado a instalação do Elasticsearch, iremos partir para instalação do Kibana.

# Mas o que é o Kibana?

Kibana é uma plataforma de analise e visualização de dados, projetada para trabalhar com Elasticsearch. Com ele é possível a compreensão de grandes volumes de dados, sendo possível compartilhar dashboards dinâmicos que exibem alterações em tempo real.

Através dela pode-se criar gráficos de pizza, linha, histograma, gráfico de geolocalização, analisar relacionamentos com gráficos, e explorar anormalidades com Machine Learning.

Neste exemplos temos como ira funcionar a comunicação entre eles:

![1](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Arquitetura%20ELK_zpsons9a48w.png) 

# Instalando o Kibana

Neste etapa iremos instalar o Kibana através do catalogo do rancher novamente como fizemos com o Elasticsearch.
> PORTA -> Porta do Kibana(5601 é a porta padrão).

Basta acessar o catálogo do Rancher:

Na barra de menu superior da interface do usuário do Rancher, clique em Catalog e , em seguida, All.

Usando a caixa de pesquisa no canto superior direito, pesquise por "Kibana".

Você verá uma unica versão do Kibana disponível.
![1](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/kibana%201_zpshvh6lnyq.png) 

Clique em View Details . Você precisará preencher algumas informações simples.
Para iniciar a instalação, clique em Launch.

![2](http://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Kibana%202_zpshwvqyn60.png) 

Apos a inicialização de todos os containers abra em seu navegador e acesse http://seu-ip:5601 e seu kibana já estará UP.

![3](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/kibana_first_zpsvmgogrux.png) 

Com a etapa acima realizada iremos partir para a instalação do logstash e do beats que será responsável pela coletas nos servidores monitorados.
 
Próximo: [Logstash And Beats](https://github.com/GustavoEsser/AMBEC/wiki/Logstash-and-Beats)