Apos termos realizado a instalação do Docker iremos partir para instalação do rancher server que ficara em um servidor somente para a ele.

# Mas o que é o Rancher?

> "Entenda o Rancher como um painel de controle e gerenciamento para sua infraestrutura de containers". 

O Rancher é uma plataforma de software de código aberto que permite às organizações executar e gerenciar o Docker e o Kubernetes na produção. Com o Rancher, as organizações não precisam mais criar uma plataforma de serviços de contêiner do zero usando um conjunto distinto de tecnologias de código aberto. O Rancher fornece toda a pilha de software necessária para gerenciar contêineres na produção.

# Instalação 

Uma das inúmeras vantagens do Rancher é que ele roda dentro de um container Docker, então para fazer sua instalação, basta executar o comando:

```
$ docker run -d --restart=unless-stopped -p 8080:8080 rancher/server:stable
```
Ao final da instalação, você verá a seguinte tela,

![1](https://i1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Captura%20de%20Tela%202018-11-28%20as%2020.54.37_zpsjpnu3d9g.png) 

``Observação: a porta 8080 deve estar liberada em seu firewall. ``

Acessando o Rancher Server

Para acessar o Rancher, abre um browser e acesse o endereço

http://<IP_DO_SERVIDOR>:8080

![2](http://i1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/Captura%20de%20Tela%202018-11-28%20as%2020.56.52_zpsb5intbsr.png) 






