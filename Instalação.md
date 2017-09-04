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