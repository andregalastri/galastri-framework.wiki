# INSTALAÇÃO

Instalação do Galastri Framework.


## REQUISITOS

É necessário que seu ambiente tenha os seguintes softwares instalados e configurados:
- Servidor HTTP [Apache](https://httpd.apache.org/) (2.4 ou superior) ou equivalente com suporte a configurações **.htaccess**
- [PHP](https://www.php.net/) (7.4 ou superior)

Você pode fazer a instalação destes softwares separadamente e configurá-los da maneira que desejar.<br>
Também é possível utilizar um pacote de software de servidores, como o [XAMPP](https://www.apachefriends.org/pt_br/index.html) ou similares, desde que contenha os software com as versões listadas acima.
<br>
<br>
**IMPORTANTE**<br>
Este framework utiliza arquivo **.htaccess** para redirecionar as requisições para o arquivo **index.php**. Por causa disso necessário que o módulo de reescrita `mod_rewrite` do Apache (ou do servidor HTTP que estiver usando) esteja instalado e ativado.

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

## INSTALAÇÃO
O framework trabalha com a separação dos arquivos de acesso público e dos arquivos de projeto. Os arquivos de projeto podem ficar em qualquer parte do seu ambiente. Já os arquivos de acesso público precisam estar no diretório público, conforme a configuração do seu servidor HTTP.

### 1. Arquivos públicos

Em seu ambiente você provavelmente possui um **diretório público** chamado **public_html** ou **www**, ou algum outro que você tenha configurado manualmente em seu servidor HTTP. Este diretório público é onde se colocam os arquivos que serão acessados pelos usuários de seu site ou sistema.

1. Vá até o local onde você baixou o framework;
1. Você verá que ali há uma pasta chamada **public_html**. Dentro dela há os seguintes arquivos:

   * **.htaccess**
   * **index.php**

1. Mova estes arquivos para dentro do seu diretório público.
   
   **EXEMPLO**:<br>
   Supondo que seu diretório público seja **www**, os arquivos deverão ficar dentro desta pasta, conforme a estrutura abaixo:
   ```
   www
   ├── .htaccess
   └── index.php
   ```

   Também é possível colocar os arquivos em uma subpasta, conforme a estrutura abaixo.<br>
   ```
   www
   └── meu_projeto
       ├── .htaccess
       └── index.php
   ```
   *NOTE:* Ao fazer desta forma, você deverá fazer uma configuração adicional no arquivo de configuração de projeto localizado em `app/config/project.php`, informando no parâmetro `urlRoot` o caminho até à subpasta onde os arquivos estão.

***

 Agora edite o arquivo **index.php** e modifique o valor de `$projectDirectory = '..'` para o caminho do diretório onde você extraiu os arquivos do framework.
   > **EXEMPLOS**:<br><br>
   > Windows
   > ```php
   > $projectDirectory = 'C://Users/Documents/Projetos/meu_projeto';
   > ```
   > Linux
   > ```php
   > $projectDirectory = '/home/Meus Projetos/meu_projeto';
   > ```
   **NOTA**<br>
   Você também pode utilizar caminhos relativos (iniciados com ..) ao invés de caminhos específicos. Neste caso, o caminho tem como ponto inicial a localização do seu diretório público.



***

**IMPORTANTE**
Perceba que seus arquivos de projeto não precisam ficar dentro do diretório público para o funcionamento do framework, pois isso significaria uma grave ameaça à segurança de seu projeto. Por questões de segurança, sempre mantenha os arquivos de projeto fora do diretório público.

***
