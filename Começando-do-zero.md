# MultiCloud

Conforme definimos em nossa arquitetura na primeira camada recomendamos o uso de um ambiente em cloud computing ou virtualização, devido a facilidade para aumentar e diminuir os recursos das maquinas virtuais. conforme seu ambiente monitorado cresce você pode escalar as ferramenta de analise e prevenção também conforme sua demanda.

Abaixo segue os getting started para subir seu primeiro ambiente em cloud computing nos principais fornecedores atualmente. 

[Amazon - AWS](https://aws.amazon.com/pt/getting-started/)  
[Google Cloud](https://cloud.google.com/getting-started/)  
[Brascloud](https://wiki.brascloud.com.br/display/PA/Getting+Started)  
[Microsoft Azure](https://azure.microsoft.com/pt-br/get-started/)  
[Digital Ocean](https://www.digitalocean.com/community/tags/getting-started?type=tutorials)  

Recomendamos que avalie cada fornecedor com base na usabilidade do portal, latência e custos,fica a critério do utilizador a escolha de seu provedor.  

Observação: Iremos utilizar o sistema operacional linux (Red Hat, CentOS, Debian) 

Serão necessário 3 hosts com seguinte configuração: 

| Host| CPU | Memoria| Disco|
| ------------- |:-------------: |:-------------:| -----:|
| Rancher Manager - 01 | 1 | 2GB  | 50GB  |
| Rancher Host - 01    | 2 | 4GB  | 100GB |
| Rancher Host - 02    | 2 | 4GB  | 100GB |

Seguindo o modelo de arquitetura abaixo:

# Arquitetura 

![Hosts](https://oi1247.photobucket.com/albums/gg627/gustavo1110/AMBEC/hosts_zpsdeiso7nf.png)

  
Próximo: [Docker](https://github.com/GustavoEsser/AMBEC/wiki/Docker)
