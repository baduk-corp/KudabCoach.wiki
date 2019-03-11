# PHP

Para a instalação do php é preciso baixar o [instalador Windows](https://windows.php.net/download#php-7.3).
Após baixado é necessário extrair para uma pasta do computador e adiciona-lo ao path do Windows.
Para testar pode ser executado o comando `php --version`

# Composer

Após a instalação do php precisamos instalar o composer. Pode ser feito de duas formas, baixando o [instalador](https://getcomposer.org/Composer-Setup.exe) ou executando os seguintes comandos:
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '48e3236262b34d30969dca3c37281b3b4bbe3221bda826ac6a9a62d6444cdb0dcd0615698a5cbe587c3f0fe57a54d8f5') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```
# Laravel
Para a instalação do Framework Laravel precisamos abrir um terminal e digitar o seguinte comando: `composer global require laravel/installer`. Após instalado, é necessário incluir o laravel ao PATH com o caminho `%USERPROFILE%\AppData\Roaming\Composer\vendor\bin`

Para testar pode ser executado o seguinte comando: `laravel new blog`

# PostgreSQL
Pode ser baixado no [link](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads), escolhendo a ultima versão para Windows.
