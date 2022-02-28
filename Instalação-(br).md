# COMEÇANDO
O **Galastri Framework** é bem simples e direto na hora da instalação. Existem diversas formas para executá-lo. Aqui, daremos alguns exêmplos básicos de como iniciar um ambiente para você começar a utilizá-lo!
<br>

## DOWNLOAD
Escolha uma das formas de baixar o **Galastri Framework**:

**Baixar pelo link:**<br>
1. Baixe o arquivo através do link https://github.com/andregalastri/galastri-framework/archive/refs/heads/main.zip
1. Extraia o arquivo baixado em um diretório de sua preferência.

**Baixar pelo `git clone`:**
1. Abra o seu software de terminal ou linha de comando;
1. Navegue até o diretório onde deseja que o framework seja baixado;
1. Digite e execute o comando abaixo:<br>
**`git clone https://github.com/andregalastri/galastri-framework.git`**

Qualquer uma das duas formas vão baixar exatamente o mesmo pacote de arquivos necessários para o funcionamento do framework.

<br>

## MÃOS À OBRA!
Uma vez baixado e extraído os arquivos do framework, acesse o local onde eles estão. Você verá que existe uma pasta chamada **`public_html`**. Dentro dela, há um arquivo chamado **`index.php`**. Este é o arquivo que irá inicializar o framework, portanto, é necessário que executemos este arquivo em um servidor HTTP com [PHP](https://www.php.net/) (7.4 ou superior).

Existem várias formas de executar tal arquivo. Veja abaixo alguns exemplos de como fazer:

<br>

<table>
<tr><td width="24" valign="top">
<img src="https://user-images.githubusercontent.com/49572917/156057214-abbe4f9f-3243-4971-9d56-ce0f8e97250b.png" width="24" height="24">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</td>
<td width="9999"><span><b>UTILIZANDO O SERVIDOR EMBUTIDO DO PHP</b></span><br>
<sup>Com certeza a forma mais fácil para conhecer o framework!</sup>
<br><br>

Escolha abaixo seu sistema operacional
<details>
<summary><b>
<img src="https://user-images.githubusercontent.com/49572917/156066901-c3e3b987-2c40-44d4-8c2d-fa8be93ac2a7.png"> Windows</b></summary>
<br>

* Baixe o [PHP para Windows](https://windows.php.net/download) na versão 7.4 ou superior. Prefira a versão **Non Thread Safe** empacotada em arquivo ZIP;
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
* Abra a Linha de Comando (CMD) e execute o seguinte comando. Lembre-se de preencher o caminho para o `public_html\index.php` onde você extraiu os arquivos do framework.
   ```cmd
   cd C:\php
   php.exe -S localhost:8000 C:\CAMIMHO\ATÉ\O\public_html\index.php
   ```
* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br>
   <img src="https://user-images.githubusercontent.com/49572917/156065451-500b45da-f05b-4968-922d-fe462e38d5d0.png">

</details>

<details>
<summary><img src="https://user-images.githubusercontent.com/49572917/156069763-66157e51-a05a-45c0-bf4b-24b16b971d22.png"> <b>Ubuntu/Debian</b></summary>
<br>

* Abra o terminal e execute o comando abaixo
   ```bash
   sudo apt install php php-fileinfo php-mbstring php-pdo-mysql php-pdo-pgsql php-pdo-sqlite
   ```
* Assim que a instalação terminar execute o seguinte comando. Lembre-se de preencher o caminho para o `public_html\index.php` onde você extraiu os arquivos do framework.
   ```bash
   php -S localhost:8000 C:\CAMIMHO\ATÉ\O\public_html\index.php
   ```
* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br>
   <img src="https://user-images.githubusercontent.com/49572917/156065451-500b45da-f05b-4968-922d-fe462e38d5d0.png">
</details>

</td></tr>
</table>
