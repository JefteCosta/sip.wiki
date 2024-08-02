## Arquitetura SIP
A arquitetura do protocolo SIP (Session Initiation Protocol) é composta por quatro principais componentes que trabalham em conjunto para permitir a comunicação em redes IP. Estes componentes são: SIP User Agents, SIP Proxy Servers, SIP Redirect Servers e SIP Registrar Servers. Juntos, formam a infraestrutura básica de uma rede SIP.

## SIP User Agents (UAs)
Os User Agents (UAs) são as entidades SIP que interagem diretamente com os usuários. Eles possuem a capacidade de enviar e receber requisições SIP, podendo atuar tanto como clientes (User Agent Clients - UAC) quanto como servidores (User Agent Servers - UAS).

* UAC: Envia requisições e recebe respostas.
* UAS: Recebe requisições e envia respostas.
## SIP Proxy Servers
Os Proxy Servers são servidores intermediários que recebem requisições SIP e as encaminham para outros servidores mais próximos do destino. Existem dois ### tipos de Proxy Servers:

* Stateful Proxy Server: Mantém o estado das transações, o que permite dividir chamadas (Forking) para múltiplos servidores na tentativa de localizar o usuário. Este tipo de servidor é mais confiável, capaz de computar custos de chamadas e geralmente usa o protocolo TCP.

* Stateless Proxy Server: Não armazena o estado das transações, simplesmente encaminha as requisições e respostas. Este tipo de servidor é mais rápido, mas menos confiável e incapaz de computar custos de chamadas.

## SIP Redirect Servers
Os Redirect Servers respondem às requisições dos User Agents fornecendo informações sobre o nome e a localização dos usuários, mas não encaminham as requisições. Eles essencialmente redirecionam o UAC para o local correto.

## SIP Registrar Servers
Os Registrar Servers são responsáveis por armazenar registros sobre os usuários e fornecer serviços de localização. Eles permitem que os User Agents se registrem na rede, mantendo um banco de dados de informações de contato dos usuários.

## Conclusão
A arquitetura SIP, com seus componentes distintos mas complementares, proporciona uma infraestrutura robusta e escalável para comunicação multimídia em redes IP. Cada componente desempenha um papel crucial, desde a interação direta com os usuários até a gestão e encaminhamento de chamadas, garantindo a flexibilidade e eficiência das redes SIP.

**Referências**
[RFC 3261: SIP: Session Initiation Protocol](https://www.rfc-editor.org/info/rfc3261)
[Wikipedia: Session Initiation Protocol](https://en.wikipedia.org/wiki/Session_Initiation_Protocol)