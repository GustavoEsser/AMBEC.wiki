# O que é o Docker?
Docker é uma plataforma Open Source escrito em Go, que é uma linguagem de programação de alto desempenho desenvolvida dentro do Google, que facilita a criação e administração de ambientes isolados.

Docker não é um sistema de virtualização tradicional. Enquanto em um ambiente de virtualização tradicional nós temos um S.O. completo e isolado, dentro do Docker nós temos recursos isolados que utilizando bibliotecas de kernel em comum (entre host e container), isso é possível pois o Docker utiliza como backend o nosso conhecido LXC.

![Arquitetura](https://www.mundodocker.com.br/wp-content/uploads/2015/06/lxc-vm.jpg)


# O que é o Rancher?

> Entenda o Rancher como um painel de controle e gerenciamento para sua infraestrutura de containers. 

O Rancher é uma plataforma de software de código aberto que permite às organizações executar e gerenciar o Docker e o Kubernetes na produção. Com o Rancher, as organizações não precisam mais criar uma plataforma de serviços de contêiner do zero usando um conjunto distinto de tecnologias de código aberto. O Rancher fornece toda a pilha de software necessária para gerenciar contêineres na produção.