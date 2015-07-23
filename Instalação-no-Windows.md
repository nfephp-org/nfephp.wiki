Estou dando uma olhada na NFePHP e resolvi fazer uns testes. Meu ambiente é Windows 7 com xampp 1.7.4 e gostaria de compartilhar as dicas de como fiz para instalar:
 
* Ocorreu um problema com a classe Mail do PEAR: Incluí a linha abaixo na classe Mail_mail do PEAR (deve haver uma forma mais elegante, configurando corretamente include_path etc).
require_once "Mail.php";
* Ocorreu um erro com o PHP Open SSL: Criei a linha abaixo na lista de extensões do PHP (PHP.INI)
extension=php_openssl.dll
* Ocorreu um problema com o caminho do diretório NFE : Informei o caminho escapando as barras invertidas, exemplo: `"C:\\xampp\\htdocs\\minhaempresa\\nfe"`
No caminho da logomarca também pode ocorrer esse problema.
* Ocorreu um erro ao tentar carregar o módulo CURL do PHP : Criei a linha abaixo na lista de extensões do PHP (PHP.INI)
extension=php_curl.dll

Espero que seja útil.

> por Dieison Rabêlo