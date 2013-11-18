Quando ocorrem os erros 238 e 239 reportados pela SEFAZ, isso diz respeito ao numero de versão indicado no arquivo nfe_ws2.xml ou nfe_ws3.xml (para NFe) e no cte_ws1.xml para CTe.

O novo arquivo nfe_ws3.xml tem a seguinte estrutura :
```xml
<?xml version="1.0" encoding="utf-8"?>
<WS xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" >
    <NFe>
        <modelo>55</modelo>
        <UF>
            <sigla>AN</sigla>
            <homologacao>
                 <RecepcaoEvento method='nfeRecepcaoEvento' version='1.00'>https://hom.nfe.fazenda.gov.br/RecepcaoEvento/RecepcaoEvento.asmx</RecepcaoEvento>          
                 <NfeConsultaDest method='nfeConsultaNFDest' version='1.01'>https://hom.nfe.fazenda.gov.br/NFeConsultaDest/NFeConsultaDest.asmx</NfeConsultaDest>
                 <NfeDownloadNF method='nfeDownloadNF' version='1.00'>https://hom.nfe.fazenda.gov.br/NfeDownloadNF/NfeDownloadNF.asmx</NfeDownloadNF>
            </homologacao>
            <producao>
                <RecepcaoEvento method='nfeRecepcaoEvento' version='1.00'>https://www.nfe.fazenda.gov.br/RecepcaoEvento/RecepcaoEvento.asmx</RecepcaoEvento>            
                <NfeConsultaDest method='nfeConsultaNFDest' version='1.01'>https://www.nfe.fazenda.gov.br/NFeConsultaDest/NFeConsultaDest.asmx</NfeConsultaDest>
                <NfeDownloadNF method='nfeDownloadNF' version='1.00'>https://www.nfe.fazenda.gov.br/NfeDownloadNF/NfeDownloadNF.asmx</NfeDownloadNF>
            </producao>
        </UF>
         .
         .
         . 
    </NFe>
    <NFe>
        <modelo>65</modelo>
        <UF>
            <sigla>AC</sigla>
            <homologacao>
                   <NfeConsultaQR method='QR-CODE' version='3.10'>http://hml.sefaznet.ac.gov.br</NfeConsultaQR>
               </homologacao>
               <producao>
                  <NfeConsultaQR method='QR-CODE' version='3.10'>http://www.sefaznet.ac.gov.br/nfe/NFe.jsp</NfeConsultaQR>    
               </producao>
           </UF>
           .
           .
           .
       </NFe>
</WS>
```
Onde o numero de versão é indicado em cada um dos serviços cadastrados.

Para resolver esse erro (238 e 239) devem ser corrigidos esses números de versão, referentes ao serviço que está dando esse erro.
Por exemplo o numero de versão dos QR-CODE não é 3.10 mas sim 100 colocando 100 no campo version esse problema deve ser resolvido.


