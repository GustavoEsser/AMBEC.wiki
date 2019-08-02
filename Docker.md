Apos definirmos nosso ambiente linux iremos partir para parte de instalação do gerenciamento da infraestrutura, conforme definimos na arquitetura iremos utilizar nossas ferramentas em docker, com o objetivo de atender um dos princípios da arquitetura ser escalável e dinâmica.      

# Mas o que é o Docker?
Docker é uma plataforma Open Source escrito em Go, que é uma linguagem de programação de alto desempenho desenvolvida dentro do Google, que facilita a criação e administração de ambientes isolados.

Docker não é um sistema de virtualização tradicional. Enquanto em um ambiente de virtualização tradicional nós temos um S.O. completo e isolado, dentro do Docker nós temos recursos isolados que utilizando bibliotecas de kernel em comum (entre host e container), isso é possível pois o Docker utiliza como backend o nosso conhecido LXC.

Abaixo podemos ver uma figura que ilustra essa diferença:

![Arquitetura](https://www.mundodocker.com.br/wp-content/uploads/2015/06/lxc-vm.jpg)

# Instalando o Docker

Neste etapa iremos instalar o docker em sua versão 17.03 em nossos 3 hosts conforme tutorial abaixo que serve para qualquer tipo de distribuição linux. 

```
$ sudo curl https://releases.rancher.com/install-docker/17.03.sh | sh
```
o comando acima faz o download de um script e inicia a instalação do Docker em sua versão 17.03.

Ao final da instalação, você verá a seguinte tela, que mostra que o Docker versão 17.03.2-ce foi instalado e pergunta se você que executar o comando para evitar que você precise digitar “sudo” sempre que for rodar algum comando Docker.

![1](http://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/instalacao-rancher-2_zpsngjzyues.jpg) 

```
sudo usermod -aG docker $USER
```
onde esta o $USER é o nome do seu usuário, será necessário fazer um logout do usuário para funcionar.

Para realizarmos o teste e verificar que esta tudo funcionando rode o comando abaixo.

```
docker run hello-world
```
o resultado do comando sera este abaixo:

![2](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/instalacao-rancher-3_zpsvf48aqnf.jpg) 

O próximo passo, é configurar o Docker para inicializar junto com o SO, assim, se caso a sua VM reiniciar, o Docker será inicializado automaticamente.
```
$ sudo systemctl enable docker
```
Com a etapa acima realizada iremos partir para a instalação do rancher que sera uma interface gráfica para administração de nosso containers.
  
Próximo: [Rancher](https://github.com/GustavoEsser/AMBEC/wiki/Rancher)
