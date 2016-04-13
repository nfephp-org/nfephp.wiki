# Este documento está em elaboração. Não use!!!!!!!!!!!!

## Requisitos
git   
composer   
configuração do apache   

## Instalação
Aparentemente há mais de uma forma de realizar a instalação.  
Nesse parte será feito via clone do repositório git, em linha de comando.

    git clone https://github.com/nfephp-org/nfephp.git
    cd nfephp
    composer update

O nfephp será instalado na pasta nfephp.  
O composer irá criar uma pasta vendor com todas as dependências do nfephp.  
Caso você não tenha o composer pegue em https://getcomposer.org/download/   

A partir desse ponto deve-se ter acesso via web na pasta da aplicação, por exemplo http://localhost/nfephp.   
A configuração do servidor web, no meu caso o apache não está no escopo desse documento.
Vá para

     http://localhost/nfephp/install
