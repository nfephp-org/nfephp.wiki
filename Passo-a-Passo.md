A intenção desse wiki é indicar quais são os passos principais para usar a API.

Pré-Requisito
====

É obrigatório que você seja um programador e tenha um mínimo de experiencia antes de continuar, se não for um programador DESISTA.

Se você não é um programador de php, ou está muito desatualizado com a linguagem, é muito importante de você estude o que está indicado na seção [Linguagem PHP](https://github.com/nfephp-org/nfephp/wiki/Ferramentas-de-Desenvolvimento-Web#Linguagem PHP) da página dos desenvolvedores, antes de continuar.

Ambiente
====

O ambiente para a instalação da API deve conter os requisitos indicados no arquivo [composer.json](https://github.com/nfephp-org/nfephp/blob/develop/composer.json) quanto à versão do PHP e de seus módulos.
É isso ai você tem que conhecer e entender o composer.json, para isso veja o [Composer Cheat Sheet for developers](http://composer.json.jolicode.com/)
Muitos desses módulos do PHP não são instalados por default e necessitam de instalação orientada [Instalação do PHP](https://github.com/nfephp-org/nfephp/wiki/Instala%C3%A7%C3%A3o).

Mas uma vez que os componentes estejam instalados a API deve funcionar sem problemas.
 
_NOTA: Alguns sistemas podem instalar versões incompatíveis ou com "BUGS" desses módulos, especialmente aqueles usados para a comunicação (cURL) e o que usa os certificados digitais (OpenSSL). Mais a frente iremos falar disso novamente._

Instalação
====

A instalação da API pode e deve ser feita preferencialmente com o auxilio do [composer](https://getcomposer.org/). É importante ver que esse gerenciador de pacotes facilita enormemente o trabalho de qualquer programador.

O indice de pacotes disponibilizados para o composer está em [Packgist](https://packagist.org/). Ao usar o packagist e o composer você deve ter uma atenção redobrada pois existem muitos "forks" (copias) de projetos e em geral esses "forks" foram alterados de alguma maneira ou não são mantidos atualizados então "tome cuidado". 

O nosso projeto pode ser visualizado em [NFePHP-ORG](https://packagist.org/packages/nfephp-org/nfephp) no packagist. Veja que todas as versões do projeto aparecem na página, e muitas outras informações.
Para baixar o pacote e todas as suas dependências de uma só vez é só ir para a raiz de seu sistema e executar o comando:  
```
composer require nfephp-org/nfephp dev-develop
```
Veja que com esse comando será criado um arquivo denominado "composer.json" e uma pasta chamada "vendor" e dentro dessa pasta "vendor" serão instalados todos as pastas da API de suas dependências.
Agora vamos dizer que houve uma alteração, uma correção de "BUG" e você precisa atualizar o NFePHP, é só dar o seguinte comando:
```
composer update
```
Pronto o composer vai baixar todos os arquivos que sofreram alterações em relação a última instalação. Agora ficou bem fácil manter as coisas funcionando !


 
