## COMPOSER

A nova versão da API irá utilizar um recurso muito interessante e um grande facilitador para a instalação da API.

Para instalar o composer via cURL, em linux é muito fácil.

Em sua pasta de trabalho digite :

``curl -sS https://getcomposer.org/installer | php``

Depois para facilitar a digitação e os processos posteriores mova o arquivo phar para a pasta /usr/local/bin :

``sudo mv composer.phar /usr/local/bin/composer``

Para utilizar o composer é necessário o arquivo json com as dependências no diretório local, denominado composer.json e o comando :

``composer install``

## PHP_CodeSniffer

O PHPCS é uma ferramenta para verificar se seu código atende aos requisitos de estilo estabelecidos pelo projeto, que no caso é o PSR-2.
Para instalar podemos usar o pear com :

``sudo pear install PHP_CodeSniffer``

E para verificar se o seu código atende aos requisitos de estilo podemos usar :

``phpcs --standard=PSR2 --report-file=<nome do arquivo com o report> <nome do arquivo com o código>``