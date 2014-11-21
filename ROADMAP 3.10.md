
### Requisitos Básicos

* PSR-2
* SOLID
* namespaces
* autoload
* composer

## Compartimentação do código
O projeto será dividido em várias subclasses como já esta ocorrendo.
* NFe
* CTe
* MDFe
* NFSe
* CLe
* Common
* * Certificate
* * Components
* * DateTime
* * Document
* * Exception
* * Mail
* * Soap
* * Util


Integração entre todos os modelos de documentos eletrônicos do SPED

Todos os documentos eletrônicos do SPED usam coisas em comum e é "IMPERATIVO" que as duplicações dos códigos sejam removidas

Todas as classes de comunicação com a SEFAZ devem prover os mesmos métodos atraves de uma interface única

