Apos termos realizado a instalação do Rancher server iremos adicionar pelo menos um host ao rancher server. mas antes iremos criar nosso ambiente AMBEC.

# O que é um ambiente?

O Rancher suporta agrupamento de recursos em vários ambientes. Cada um com seu próprio conjunto de serviços e recursos de infraestrutura  gerenciado por um ou mais usuários ou equipes.

Para configurar um novo ambiente:
Acesse o servidor do Rancher em http://<ip-rancher-server>:8080

Clique em Default >> Manage Environments >> Add Environment

Preencha os campos e clique em Create

![1](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/instalacao-rancher-2-1_zpsqfyzb6md.jpg) 

![2](http://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/instalacao-rancher-2-2_zpso8p5yial.jpg)
 
![3](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Rancher_AMBEC_zpspjaq6sqq.png) 

# Adicionando Hosts no Rancher

## Mas o que é o host?

Antes de adicionar seu primeiro serviço ou iniciar um contêiner, você deve adicionar pelo menos um único host Linux que suporte o Docker e seja capaz de se comunicar com o servidor Rancher via HTTP. O Rancher suporta a adição de hosts Linux na forma de uma máquina virtual ou física de qualquer fornecedor de nuvem pública, nuvens local ou mesmo em servidores bare metal (físicos).

``Observação: Para adicionar um host e necessário ter o docker instalado conforme a primeira etapa`` [Docker](https://github.com/GustavoEsser/AMBEC/wiki/Docker). 

### Para adicionar um host local: 

Com o seu host já preparado – Docker instalado e configurado, na tela principal do Rancher Server:

Clique em Infrastructure >> Hosts >> Add Host

![4](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/instalacao-rancher-2-4_zpsoncbsoc9.jpg) 

Selecione a opção Custom >> Preencha o IP do servidor host (192.168.25.50 no exemplo) >> copie o comando gerado >> Close

![5](http://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/HOST%20ADD_zpsflh7dgbb.png) 

O próximo passo, é executar o comando gerado pelo Rancher em seu host:

```
sudo docker run -e CATTLE_AGENT_IP="192.168.25.50"  --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib/rancher rancher/agent:v1.2.11 http://186.237.59.67:8080/v1/scripts/01F971AF3714E6BFC276:1514678400000:90xaZBoLRq6YUKLp0HGdzGrrGQY
```
O que esse comando faz é criar um container do Rancher Agent em seu host e apontar para o servidor Rancher.

Após alguns minutos, o seu host já deve aparecer no painel do Rancher

![6](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Captura%20de%20Tela%202018-11-28%20as%2022.24.15_zpsrqtno04o.png) 

Com a etapa acima realizada iremos partir para a instalação do Elasticsearch que e uma ferramentas que permite o processamento (consulta) de conjuntos massivos de dados textuais em tempo real.

Próximo: [Elasticsearch ](https://github.com/GustavoEsser/AMBEC/wiki/Elasticsearch)

