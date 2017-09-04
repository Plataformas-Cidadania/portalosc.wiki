# Dependências

## Desenvolvimento
Segue a lista de dependências de ferramentas para o ambiente de desenvolvimento:

* PHP >= 7.0
* Lumen >= 5.3
* Composer >= 1.0.0
* Postgres >= 9.4
* PostGIS >= 2.1
* Redis >= 3.2.6

## Produção
Segue a lista de dependências de ferramentas para o ambiente de produção:

* Apache HTTP Server >= 2.0.0
* PHP >= 7.0
* Postgres >= 9.4
* PostGIS >= 2.1
* Redis >= 3.2.6

## Instalação das Dependências
Nesta seção é apresentada um rápido tutorial de instalação das ferramentas de dependências para a instalação da API numa máquina com sistema operacional Linux, com gerenciador de pacote Apt.

### Apache HTTP Server
A instalação pode ser realizada utilizando o seguinte comando:

```sh
sudo apt-get install apache2
```

### PHP 7.0
A instalação pode ser realizada utilizando os seguintes comandos:

```sh
sudo apt-get install python-software- properties
sudo add-apt- repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php7.0
```

### PostgreSQL 9.6
A instalação pode ser realizada utilizando o seguinte comando:

```sh
sudo apt-get install postgresql-9.6 postgresql-contrib
```

### PostGIS 2.1
A instalação pode ser realizada utilizando o seguinte comando:

```sh
sudo apt-get install postgis postgresql-9.3-postgis-2.1
```

### Instalação de Pacotes do Linux
Além destas ferramentas, em ambientes Linux, há a dependência da instalação de alguns pacotes. A seguir estão estas dependências com os comandos necessários para as instalações:

```sh
sudo apt-get install curl
sudo apt-get install libapache2-mod-php7.0
sudo apt-get install php7.0-pgsql
sudo apt-get install php7.0-cli
sudo apt-get install php7.0-cgi
sudo apt-get install php7.0-curl
sudo apt-get install php7.0-json
sudo apt-get install php7.0-mcrypt
sudo apt-get install php7.0-mbstring
```

# Instalação da API

## Preparação do Banco de Dados
A estrutura do banco de dados do Mapa das Organizações da Sociedade Civil, pode ser restaurado utilizando o material encontrado no seguinte repositório: [https://github.com/Plataformas-Cidadania/mapa_osc_database](https://github.com/Plataformas-Cidadania/mapa_osc_database).

Ainda há a possibilidade de restaurar banco de dados do Mapa das Organizações da Sociedade Civil, com os dados inclusos, através do backup do banco de dados desenvolvido durante o etapa de desenvolvimento. Este backup estará disponível somente aos integrantes da equipe do Mapa das Organizações da Sociedade Civil por meio do [Ipea Nuvem](nuvem.ipea.gov.br). A restauração pode ser realizada usando o seguinte comando:

```sh
psql -U usuario banco < arquivo
```

## Configuração do PHP
Para configurar o PHP para executar a API, é necessário adicionar as seguintes linhas no arquivo /etc/php/7.0/apache2/php.ini:

```sh
extension=php_mbstring.so
extension=php_openssl.so
extension=php_pdo_pgsql.so
```

## Configuração para Execução da API
Para colocar a API para ser executada, ficando disponível para os clientes, é necessário colocar a API para ser executada sob um servidor web ou então executar diretamente com o PHP. Nas subseções a seguir, estão os passos necessários para deixar a API disponível usando o Apache HTTP Server e o PHP.

### Execução pelo Apache HTTP Server
Para colocar a API para ser executada sob o Apache HTTP Server, pode ser realizado as seguintes configurações:

Adicionar ao diretório /etc/apache2/sites-available um arquivo .conf, ou adicionar em um arquivo já existente, as configurações necessárias para levantar os serviços nas portas desejadas. É necessário alterar os arquivos de ErrorLog e CustomLog de cada porta configurada, para que cada serviço tenha seus próprios arquivos de log. No exemplo a seguir mostra a configuração de uma porta:

```
<VirtualHost *:80>
    ServerName projeto.com

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/projeto/public/index.php

    ErrorLog ${APACHE_LOG_DIR}/error_80.log
    CustomLog ${APACHE_LOG_DIR}/access_80.log combined
</VirtualHost>
```

Para serviços executados com SSL, adicionar ao diretório /etc/apache2/sites-available um arquivo .conf, ou adicionar em um arquivo já existente, as seguintes configurações:

```
<VirtualHost *:443>
    ServerName projeto.com

    DocumentRoot /var/www/projeto/public/index.php

    <Directory "/var/www/projeto/public/index.php">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error_443_ssl.log
    ServerSignature Off
    CustomLog ${APACHE_LOG_DIR}/access_443_ssl.log combined 

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/projeto.pem
    SSLCertificateKeyFile /etc/ssl/private/projeto.key
</VirtualHost>
```

Habilitar no arquivo /etc/apache2/ports.conf, configure as portas onde serão executados os serviços configurados acima. A seguir um exemplo desta habilitação:

```
Listen 80
```

Para habilitar portas com SSL, configure da seguinte forma:

```
<IfModule ssl_module>
    Listen 443
</IfModule>
```

## Execução pelo PHP
A execução da API diretamente pelo PHP, pode ser realizado - estando no com o código da API - com o seguinte comando:

```
php –S hostname:porta –t /public
```

Por questões de segurança e performance, é recomendado que está forma de execução seja utilizada somente em ambientes de desenvolvimento ou teste. Para o ambiente de produção é indicado que a API seja utilizado sob um servidor web.