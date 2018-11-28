Apos definirmos nosso ambiente linux iremos partir para parte de instalação do gerenciamento da infraestrutura, conforme definimos na arquitetura iremos utilizar nossas ferramentas em docker, com o objetivo de atender um dos princípios da arquitetura ser escalável e dinâmica.      

# Mas o que é o docker?
Docker é uma plataforma Open Source escrito em Go, que é uma linguagem de programação de alto desempenho desenvolvida dentro do Google, que facilita a criação e administração de ambientes isolados.

Docker não é um sistema de virtualização tradicional. Enquanto em um ambiente de virtualização tradicional nós temos um S.O. completo e isolado, dentro do Docker nós temos recursos isolados que utilizando bibliotecas de kernel em comum (entre host e container), isso é possível pois o Docker utiliza como backend o nosso conhecido LXC.

             Abaixo podemos ver uma figura que ilustra essa diferença.

![Arquitetura](https://www.mundodocker.com.br/wp-content/uploads/2015/06/lxc-vm.jpg)

Neste etapa iremos instalar o docker em sua versão 17.03 em nossos hosts conforme tutorial abaixo que serve para qualquer tipo de distribuição linux. 

<hr/> 
$ sudo curl https://releases.rancher.com/install-docker/17.03.sh | sh


Próximo: [Rancher](https://github.com/GustavoEsser/AMBEC/wiki/Rancher)
