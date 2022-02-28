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
Com certeza a forma mais fácil para conhecer o framework!
<br><br>

Escolha abaixo seu sistema operacional
<details>
<summary><b>Windows</b></summary>

<table>
<tr><td width="500">
<br>

* Baixe o [PHP para Windows](https://windows.php.net/download) na versão 7.4 ou superior. Prefira a versão **Non Thread Safe** empacotada em arquivo ZIP;
* Extraia os arquivos em **`C:\php`**;
* Abra a linha de comando e execute o seguinte comando. Lembre-se de preencher o caminho para o `public_html\index.php` onde você extraiu os arquivos do framework.
   ```cmd
   cd php
   php.exe -S localhost:8000 C:\CAMIMHO\ATÉ\O\public_html\index.php
   ```
* Abra seu navegador e acesse o endereço http://localhost:8000
* Você deverá ver uma tela parecida com a seguite:<br>
![image](https://user-images.githubusercontent.com/49572917/155855105-492ffc8a-9005-4016-8c98-0c75c2fe83a6.png)

</td></tr></table>

</details>
<details>
<summary><b>Linux</b></summary>
</details>

</td></tr>
</table>

## INSTALAÇÃO
O framework trabalha com a separação dos arquivos de acesso público e dos arquivos de projeto. Os arquivos de projeto podem ficar em qualquer parte do seu ambiente. Já os arquivos de acesso público precisam estar no diretório público, conforme a configuração do seu servidor HTTP.
<br><br>

### 1. Mova os arquivos públicos

Em seu ambiente você provavelmente possui um **diretório público** chamado **public_html** ou **www**, ou algum outro que você tenha configurado manualmente em seu servidor HTTP. Este diretório público é onde se colocam os arquivos que serão acessados pelos usuários de seu site ou sistema.

1. Vá até o local onde você baixou o framework;
1. Você verá que ali há uma pasta chamada **public_html**. Dentro dela há os seguintes arquivos:<br>
**.htaccess**<br>
**index.php**

1. Mova estes arquivos para dentro do seu diretório público.

   **Exemplo**:<br>
   Supondo que seu diretório público seja **www**, os arquivos deverão ficar dentro desta pasta, conforme a estrutura abaixo:
   ```
   .
   ├── www 
   │   ├── .htaccess
   │   └── index.php
   └── ...
   ```

   Também é possível colocar os arquivos em uma subpasta, conforme a estrutura abaixo.<br>
   ```
   .
   ├── www
   │   ├── subpasta
   │   │   ├── .htaccess
   │   │   └── index.php
   └── ...
   ```
   > **NOTA**: Ao fazer desta forma, você deverá fazer uma configuração adicional no arquivo de configuração de projeto localizado em `app/config/project.php`, informando no parâmetro `urlRoot` o caminho até à subpasta onde os arquivos estão.

<br>

### 2. Defina o caminho para seu projeto

Agora edite o arquivo **index.php** e modifique o valor de `$projectDirectory = '..'` para o caminho do diretório onde o framework está.

* **Exemplos**
   ```php
   // Em ambientes Windows:
   $projectDirectory = 'C:/Users/Documents/Projetos/meu_projeto';

   // Ou em ambientes Linux/Unix:
   $projectDirectory = '/home/Meus Projetos/meu_projeto';
   ```
    
> **NOTA**: Você também pode utilizar caminhos relativos (iniciados com ..) ao invés de caminhos específicos. Neste caso, o caminho tem como ponto inicial a localização do seu diretório público.

<br>

<table><tr><td width="9999">
<b>IMPORTANTE</b><br>
Perceba que seus arquivos de projeto não precisam ficar dentro do diretório público para o funcionamento do framework, pois isso significaria uma grave ameaça à segurança de seu projeto. Por questões de segurança, **sempre** mantenha os arquivos de projeto fora do diretório público.
</td></tr></table>
<br>

### 3. Faça um teste

Acesse o endereço de seu ambiente e você verá uma tela como a mostrada abaixo:

![image](https://user-images.githubusercontent.com/49572917/155855105-492ffc8a-9005-4016-8c98-0c75c2fe83a6.png)
