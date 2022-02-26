# INSTALAÇÃO

Instalação do Galastri Framework.


## REQUISITOS

É necessário que seu ambiente tenha os seguintes softwares instalados e configurados:
- Servidor HTTP [Apache](https://httpd.apache.org/) (2.4 ou superior) ou equivalente com suporte a configurações **.htaccess**
- [PHP](https://www.php.net/) (7.4 ou superior)

Você pode fazer a instalação destes softwares separadamente e configurá-los da maneira que desejar.<br>
Também é possível utilizar um pacote de software de servidores, como o [XAMPP](https://www.apachefriends.org/pt_br/index.html) ou similares, desde que contenha os software com as versões listadas acima.

<br>

<table><tr><td>
<b>IMPORTANTE</b><br>
Este framework utiliza arquivo <b>.htaccess</b> para redirecionar as requisições para o arquivo <b>index.php</b>. Por causa disso necessário que o módulo de reescrita <code>mod_rewrite</code> do Apache (ou do servidor HTTP que estiver usando) esteja instalado e ativado.
</td></tr></table>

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
<br><br>

### Estrutura básica do framework
Após baixar e extrair os arquivos, posicione-os em um diretório de sua preferência. A estrutura dos arquivos baixados é parecida com esta. Apenas os diretórios e arquivos mais:
```
.
├── app                    # Diretório do projeto
│   ├── config             # Contém as configurações do projeto
│   ├── controllers        # Contém os controllers (padrão MVC) do projeto
│   ├── views              # Contém as views (padrão MVC) das páginas do projeto
│   └── ...
├── galastri               # Diretório do framework
│   ├── core               # Contém o núcleo do framework
│   ├── extensions         # Contém extensões do núcleo do framework
│   ├── lang               # Contém pacotes de idioma do framework
│   ├── misc               # Contém arquivos sem categoria do framework
│   ├── modules            # Contém módulos do framework
│   ├── bootstrap.php      # Arquivo de inicialização do framework
│   ├── const.php          # Constantes usadas pelo framework
│   └── vardump.php        # Função global que apresenta um var_dump mais estruturado
│
├── logs                   # Contém logs gerados pelo framework
│
├── public_html            # Diretório público
│   ├── .htaccess          # Arquivo de reescrita do servidor
│   └── index.php          # Arquivo index que executa o bootstrap para inicialização
│
├── vendor                 # Diretório para arquivos de terceiros e autoloader
│   └── ...
└── ...
```

<br>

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

* **Windows**
   ```php
   $projectDirectory = 'C:\Users\Documents\Projetos\meu_projeto';
   ```

* **Linux/Unix**
   ```php
   $projectDirectory = '/home/Meus Projetos/meu_projeto';
   ```
    
> **NOTA**: Você também pode utilizar caminhos relativos (iniciados com ..) ao invés de caminhos específicos. Neste caso, o caminho tem como ponto inicial a localização do seu diretório público.

<br>

<table><tr><td>
<b>IMPORTANTE</b><br>
Perceba que seus arquivos de projeto não precisam ficar dentro do diretório público para o funcionamento do framework, pois isso significaria uma grave ameaça à segurança de seu projeto. Por questões de segurança, sempre mantenha os arquivos de projeto fora do 
</td></tr></table>

<br>

### 3. Teste

Acesse o endereço de seu ambiente (geralmente http://localhost). Você deverá ver uma tela como a mostrada abaixo:

![image](https://user-images.githubusercontent.com/49572917/155855105-492ffc8a-9005-4016-8c98-0c75c2fe83a6.png)
