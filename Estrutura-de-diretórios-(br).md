
# Estrutura de diretórios
A estrutura básica do projeto é dividida em quatro diretórios base

* O diretório `app` é onde o desenvolvedor irá criar seu projeto e configurá-lo.
* O diretório `galastri` é o framework em si e não deve ser alterado pelo desenvolvedor.
* O diretório `logs` tem a função de armazenar logs de debug sempre que for habilitado pelo desenvolvedor. Também não deve ser alterado.
* O diretório `vendor` possui o autoloader e ferramentas de terceiros usado pelo framework. Também não deve ser alterado.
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
├── vendor                 # Diretório para arquivos de terceiros e autoloader
│   └── ...
└── ...
```