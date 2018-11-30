Apos termos a realizado integração do Suricata a stack do ELK, iremos partir para a integração do Ossec Wazuh com o OpenSCAP. 


Instalando o Ossec Wazuh
O servidor Wazuh pode ser instalado em qualquer sistema operacional similar a Unix, mais comumente no Linux. É mais conveniente instalá-lo através de pacotes se estiver disponível para sua distribuição. No entanto, construir e instalá-lo a partir das fontes também é bastante simples. Existem dois componentes que você geralmente precisa instalar em um servidor Wazuh: o gerenciador e a API. Além disso, para arquiteturas distribuídas (onde o servidor Wazuh envia dados para um cluster Elastic Stack remoto), você precisará instalar Filebeat.

```
# apt-get install gcc make git libc6-dev libssl-dev
```

Depois baixe o Wazuh e instale:

```
# curl -Ls https://github.com/wazuh/wazuh/archive/v2.1.0.tar.gz | tar zx 
# cd wazuh-*
# ./install.sh
```

Quando o wizard de instalação questionar que tipo de instalação você deseja, informe server:
```
1- What kind of installation do you want (server, agent, local, hybrid or help)? server
Depois inicie o serviço:
```

```
# /var/ossec/bin/ossec-control start
```

Agora que nosso servidor já está rodando precisamos instalar a API do Wazuh:
```
# curl -sL https://deb.nodesource.com/setup_6.x | bash -
# apt-get install -y nodejs
# curl -s -o install_api.sh https://raw.githubusercontent.com/wazuh/wazuh-api/v2.1.0/install_api.sh && bash ./install_api.sh download
```

Pronto, com isso nos já temos o Ossec Wazuh e sua API funcionando perfeitamente, se você rodar um netstat -nlpt provavelmente você verá a porta 55000 em listen. Você pode acessar o endereço http://ip_wazuh:55000 para checar se a API está funcionando, o usuário/senha é foo/bar, você verá uma mensagem: “Welcome to Wazuh HIDS API”.
