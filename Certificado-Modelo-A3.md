**Os certificados A3 NÃO FUNCIONAM com o PHP!!!!**

O uso de certificado em formato A3 está em estudo para verificarmos a possibilidade futura de seu uso, porém isso irá requer programas externos para a comunicação com o token (usb drive ou smart card).

Existem ferramentas para isso, mas ainda não estão integradas ao PHP e portanto esse certificado ainda não está acessível ao sistema. Isso inclui também sistemas profissionais como o HSM (Hardware Secure Module).

Um projeto está em andamento mas ainda não foi testado, que deve permitir o acesso pelo PHP dos certificados A3 : 
[LibCryptoSec](https://projetos.labsec.ufsc.br/php5-libcryptosec/)
  

**Aparentemente existe um workaround, que usa o openssl executado via execv(php) para conseguir utilizar o certificado A3.**

**Nao veja isto como um processo simples, pois depende do driver do leitor ser instalado e do engine, da lib openssl configurada para conversar com o engine do leitor. Ou seja, se voce nao tem habilidades tecnicas elevadas, desista! O certificado A1 está baratinho nos correios e na caixa. Mais barato que o trabalho que voce terá, ok?**

Aqui abaixo um exemplo assinando pdf:

     exec('openssl smime -md sha256 -binary -outform SMIME -sign -certfile /home/user/full_chain.pem -signer        /home/user/personal.pem -inkey slot_x-id_xxxxxxxxxxxxxxx -keyform engine -in ' . $tempdoc . ' -out ' . $tempsign . ' -  engine pkcs11 -passin pass:123456');

* certfile: The path to the chain certificates (in PEM format). All certificates should be in a single file, one after the other. If your certificate authority has given you the certificates in another format (e.g. DER), see this link on how to convert them using OpenSSL.

* signer: The path to your personal certificate (its public key). You can usually export this from your token using the manufacturer's middleware.

* inkey: The slot and id of your certificate. In order to get these, from command line run "pkcs11-tool --module /usr/lib/libeTPkcs11.so --list-objects" where you have to replace the --module parameter value with the correct path for your middleware library.

* passin: The PIN of your token (after pass:)



*Mais informações:* http://linkwi.se/gr-el/blog/blog-inner/qualified-electronic-signatures-pdf-php/

