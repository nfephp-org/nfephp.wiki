Existe um "macete" para utilizar o certificado digital da CAIXA:

O problema deste certificado é que apesar de ser um certificado digital A1, ele age como se fosse um certificado digital A3 e utiliza o CSP próprio (cefcert.dll que fica na pasta csp da aplicação da caixa), que não tem suporte para o tipo de assinatura do projeto (só funciona para autenticação).

Assim, é necessário fazer com que o certificado utilize o CSP do Windows.

Os passos são:

* instalar o certificado digital conforme orientação da CEF;
* verificar o funcionamento do certificado e que o certificado consta da lista de certificados no Internet Explorer;
* exportar o certificado digital pelo Internet Explorer;
* desinstalar o aplicativo da CAIXA;
* verificar se a DLL não ficou na pasta da aplicação da CAIXA;
* importar o certificado digital exportado no item 3.

Os passos acima funcionam para windows XP e vista, mas não existe garantia de funcionamento para o windows 7, assim se o equipamento tiver windows 7, tente fazer o processo em um equipamento que tenha windows XP, o certificado gerado no item 3 deve funcionar no windows 7.

Reinstale o Certificado Digital - se não for nenhum dos casos acima, tente reinstalar o certificado digital novamente.

Fonte : http://www.flexdocs.com.br/guiaNFSe/gerar.RPS.html