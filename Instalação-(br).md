# COMEÇANDO
O **Galastri Framework** é bem simples e direto na hora da instalação. Veja abaixo alguns exêmplos básicos de como começar a utilizar!
<br>

## DOWNLOAD
Escolha uma das formas de baixar o **Galastri Framework**:

<table>
<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156080993-86920eaa-a7a3-4f52-b47a-a030cbfe35c0.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td><span><b>CRIAR PROJETO PELO COMPOSER</b></span><br>
<sup>Crie um projeto via linha de comando</sup>
<br>

1. Abra o seu terminal ou linha de comando;
1. Navegue até o diretório onde deseja criar um projeto;
1. Execute o comando abaixo:<br>
   ```bash
   composer create-project andregalastri/galastri-framework:dev-main meu_projeto
   ```
   > **IMPORTANTE**: Substitua o **`meu_projeto`** por um nome que desejar.
</td></tr>

<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156077234-7e07af90-510a-434a-a3a8-033045ed839b.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td><span><b>CLONAR PELO GIT</b></span><br>
<sup>Baixe o repositório via linha de comando</sup>
<br>

1. Abra o seu terminal ou linha de comando;
1. Navegue até o diretório onde deseja que o framework seja baixado;
1. Execute o comando abaixo:<br>
   ```bash
   git clone https://github.com/andregalastri/galastri-framework.git
   ```
</td></tr>

<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156076940-dd5e60fa-e2f7-454f-8458-35225d4d0f70.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td><span><b>BAIXAR DIRETAMENTE PELO LINK</b></span><br>
<sup>Faça o download direto</sup>
<br>

1. Baixe o arquivo através do link https://github.com/andregalastri/galastri-framework/archive/refs/heads/main.zip
1. Extraia o arquivo baixado em um diretório de sua preferência.
</td></tr>
<tr><td colspan="2"><img src="https://user-images.githubusercontent.com/49572917/156223399-83e58968-f489-4400-bf64-18c3c93f6818.png"></td></tr>
</table>

<br>

## MÃOS À OBRA!
Acesse o local onde os arquivos do framework foram baixados. Você verá que existe uma pasta chamada **`public_html`**. Dentro dela, há um arquivo chamado **`index.php`**. Este é o arquivo que irá inicializar o framework!

Para executar este arquivo vamos precisar de um servidor HTTP com [PHP](https://www.php.net/) (7.4 ou superior).

<br>

### Instalando o PHP
Antes de mais nada, precisamos instalar e configurar o PHP em seu ambiente.
<br>
Observe que, caso já tenha o PHP instalado e configurado, confira se você habilitou as extensões **`fileinfo`**, **`mbstring`**, **`pdo_mysql`**, **`pdo_pgsql`** e **`pdo_sqlite`**.


Escolha abaixo seu sistema operacional
<details>
<summary><b>
<img src="https://user-images.githubusercontent.com/49572917/156066901-c3e3b987-2c40-44d4-8c2d-fa8be93ac2a7.png"> Windows</b></summary>
<br>

* Baixe o [PHP para Windows](https://windows.php.net/download) na versão 7.4 ou superior. Escolha sempre a versão **Thread Safe**, empacotada em arquivo ZIP;
* Extraia os arquivos em **`C:\php`**;
* Acesse a pasta **`C:\php`**
   * Localize o arquivo **`php.ini-production`** e renomeie-o para **`php.ini`**;
   * Abra o **`php.ini`** no Bloco de Notas;
   * Procure pelas seguintes extensões e remova os ponto-e-virgulas da frente dos comandos para habilitá-las:
      ```ini
      extension=fileinfo
      extension=mbstring
      extension=pdo_mysql
      extension=pdo_pgsql
      extension=pdo_sqlite
      ```
    * Salve o arquivo e feche.<br><br>
</details>
<details>
<summary><img src="https://user-images.githubusercontent.com/49572917/156069763-66157e51-a05a-45c0-bf4b-24b16b971d22.png"> <b>Ubuntu/Debian</b></summary>
<br>

* Abra o terminal e execute o comando abaixo
   ```bash
   sudo apt install php php-fileinfo php-mbstring php-pdo-mysql php-pdo-pgsql php-pdo-sqlite
   ```
* Aguarde o final da instalação.
</details>

<br>

### Instalando e executando um servidor HTTP
Agora, precisamos de um servidor HTTP que rode o PHP, para que o arquivo **`index.php`** seja executado. Veja abaixo alguns exemplos de servidores.

<table>
<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156057214-abbe4f9f-3243-4971-9d56-ce0f8e97250b.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td><span><b>USAR O SERVIDOR EMBUTIDO DO PHP</b></span><br>
<sup>A forma mais rápida e fácil para conhecer o framework</sup>
<br>

Escolha abaixo seu sistema operacional
<details>
<summary><b>
<img src="https://user-images.githubusercontent.com/49572917/156066901-c3e3b987-2c40-44d4-8c2d-fa8be93ac2a7.png"> Windows</b></summary>
<br>

* Abra a Linha de Comando (CMD) e execute o seguinte comando.<br>
   ```cmd
   cd C:\php
   php.exe -S localhost:8000 C:\caminho_até_o\public_html\index.php
   ```
   > **IMPORTANTE**: substitua o **`C:\caminho_até_o\public_html\index.php`** para o caminho onde está o **`public_html/index.php`**, do framework que você acabou de baixar!
<br>

* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br><br>
   <img src="https://user-images.githubusercontent.com/49572917/156065451-500b45da-f05b-4968-922d-fe462e38d5d0.png"><br><br>
* **Pronto, você já está rodando o Galastri Framework!**
</details>

<details>
<summary><img src="https://user-images.githubusercontent.com/49572917/156069763-66157e51-a05a-45c0-bf4b-24b16b971d22.png"> <b>Ubuntu/Debian</b></summary>
<br>

* Execute o seguinte comando:
   ```bash
   php -S localhost:8000 /caminho_até_o/public_html/index.php
   ```
   > **IMPORTANTE**: substitua o **`/caminho_até_o/public_html/index.php`** para o caminho onde está o **`public_html/index.php`**, do framework que você acabou de baixar!
<br>

* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br><br>
   <img src="https://user-images.githubusercontent.com/49572917/156065451-500b45da-f05b-4968-922d-fe462e38d5d0.png"><br><br>
* **Pronto, você já está rodando o Galastri Framework!**
</details>

</td></tr>

<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156190514-e95526b0-922f-408c-bf84-fee6b31aa8f2.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td><span><b>USAR O SERVIDOR APACHE COM PHP</b></span><br>
<sup>A forma mais comum em servidores</sup>
<br>


Escolha abaixo seu sistema operacional
<details>
<summary><b>
<img src="https://user-images.githubusercontent.com/49572917/156066901-c3e3b987-2c40-44d4-8c2d-fa8be93ac2a7.png"> Windows</b></summary>
<br>

* Baixe o [Apache para Windows](https://www.apachelounge.com/download/) na versão 2.4 ou superior.
* Extraia os arquivos em uma pasta de sua preferência.
* Vá até os arquivos extraídos e mova a pasta **`Apache24`** para **`C:\`**.<br><br>
* Vamos criar um **Virtual Host** que aponte para o local onde está o **`public_html\index.php`** do nosso framework!
   * Vá até **`C:\Apache24\conf`** e edite o arquivo **`httpd.conf`**
   * Vá até o final do arquivo e cole o seguinte código:
      ```conf
      # Virtual Host Galastri Framework
      Include conf/extra/galastri-framework.conf
      ```
   * Salve o arquivo e feche.
   * Vá até **`C:\Apache24\conf\extra`** e crie um novo arquivo chamado **`galastri-framework.conf`**<br><br>
      > **IMPORTANTE**: Tenha atenção à extensão. O arquivo deve ter a extensão `.conf`
   * Abra o **`galastri-framework.conf`** e cole os comandos a seguir:
      ```conf
      Listen 8000

      <VirtualHost *:8000>
          LoadModule rewrite_module modules/mod_rewrite.so

          # PHP Libs
          PHPIniDir "C:/php"
          LoadFile "C:/php/libpq.dll"
          LoadFile "C:/php/libsqlite3.dll"
      
          # Caso seu PHP seja o 7.4, troque o php8apache2_4.dll por php7apache2_4.dll"
          LoadModule php_module "C:/php/php8apache2_4.dll"

          AddType application/x-httpd-php .php

          <IfModule dir_module>
              DirectoryIndex index.html index.php
          </IfModule>

          # Substitua o caminho abaixo pelo local onde está o public_html do framework
          DocumentRoot "C:/caminho_até_o/public_html"

          # Substitua o caminho abaixo pelo local onde está o public_html do framework   
          <Directory "C:/caminho_até_o/public_html">
              AllowOverride All
              Require all granted
          </Directory>
      </VirtualHost>
      ```
      > **IMPORTANTE**: Substitua o caminho **`C:/caminho_até_o/public_html`** pelo local onde está localizado o public_html do framework.
   * Salve o arquivo e feche <br><br>
* Vá até **`C:\Apache24\bin`** e execute o arquivo **`httpd`**
   * Dê permissão de acesso ao Firewall, caso o Windows peça, habilitando para redes domésticas, privadas e públicas.<br><br>
* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br><br>
   <img src="https://user-images.githubusercontent.com/49572917/156065451-500b45da-f05b-4968-922d-fe462e38d5d0.png"><br><br>
* **Pronto, você já está rodando o Galastri Framework!**
</details>

</details>
</td></tr>
<tr><td colspan="2"><img src="https://user-images.githubusercontent.com/49572917/156223399-83e58968-f489-4400-bf64-18c3c93f6818.png"></td></tr>
</table>
