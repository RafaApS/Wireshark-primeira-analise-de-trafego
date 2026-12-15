# Laboratório 01 — Primeira análise de tráfego com Wireshark

## Sobre o projeto

Este laboratório tem como objetivo realizar uma primeira análise prática de tráfego de rede utilizando o **Wireshark**, uma ferramenta de análise de protocolos que permite capturar e examinar pacotes transmitidos em uma rede.

A atividade foi desenvolvida com foco nos fundamentos de redes de computadores e cibersegurança, explorando a comunicação entre dispositivos, a resolução de nomes de domínio e o estabelecimento de conexões seguras.

Durante a investigação, foram analisados protocolos como DNS, TCP e TLS, buscando compreender suas funções e sua importância para a comunicação na internet.

## Objetivos

- Realizar a captura de pacotes de rede.
- Identificar os principais protocolos presentes no tráfego.
- Compreender o processo de resolução de nomes por meio do DNS.
- Analisar o estabelecimento de conexões TCP (Three-Way Handshake).
- Identificar elementos da negociação de segurança TLS.
- Aplicar filtros de exibição para facilitar a investigação.
- Documentar os resultados obtidos durante a análise.

## Ferramentas e tecnologias

| Ferramenta | Finalidade |
|---|---|
| Wireshark | Captura e análise de pacotes de rede |


## 1. Captura inicial de tráfego

A primeira etapa consistiu em selecionar a interface de rede ativa no Wireshark e iniciar a captura dos pacotes.

**Resultado da captura:**

- Total de pacotes capturados: **1.853**
- Protocolos identificados: ICMPv6, TLS, TCP, IGMP, DNS, UDP, MDNS, QUIC e SSDP.

| Protocolos | Finalidade |
| --- | ---|
| DNS | Resolução de nomes de domínio |
| TCP | Estabelecimento de conexões confiáveis |
| TLS | Proteção criptográfica das comunicações |
| ICMPv6 | Diagnóstico, controle de erros e descoberta de vizinhos em redes IPv6 |
| IGMP | Gerenciamento de associações a grupos multicast em redes IPv4 |
| UDP | Transmissão rápida de datagramas sem conexão |
| MDNS | Resolução de nomes de domínio em redes locais sem a necessidade de um servidor DNS central |
| QUIC | Transporte rápido e seguro (com criptografia embutida) sobre UDP, usado principalmente pelo HTTP/3 |



### Evidência 01 — Captura inicial

<!-- INSERIR PRINT 01: tela do Wireshark mostrando os pacotes capturados e a coluna Protocol -->

![Captura inicial do Wireshark](evidencias/captura-wireshark.png)

## 2. Análise de DNS (Domain Name System)

Nesta etapa, foi aplicado o filtro `dns` para localizar consultas e respostas relacionadas à resolução de nomes de domínio.

A análise permitiu identificar uma consulta DNS referente ao domínio `www.google.com`.

**Informações identificadas:**

- Domínio consultado: `www.google.com`
- Tipo de registro: A.
- Classe: IN (Internet).
- Consulta DNS identificada.
- Resposta DNS identificada.
- Endereço IPv4 retornado: 142.250.18.94

O registro do tipo A é utilizado para associar um nome de domínio a um endereço IPv4.

### Qual é a função do DNS?

O DNS (Domain Name System) é responsável por traduzir nomes de domínio legíveis por humanos em endereços IP numéricos correspondentes.

Esse processo permite que os dispositivos localizem os servidores de destino e estabeleçam a comunicação necessária para acessar serviços e aplicações na internet.

### Evidência 02 — Análise DNS

<!-- INSERIR PRINT 02: filtro dns aplicado, mostrando a consulta e a resposta -->

![Análise de pacotes DNS](evidencias/analise-dns.png)

## 3. Análise de TCP (Transmission Control Protocol)

Nesta etapa, foi utilizado o filtro `tcp` para identificar os pacotes relacionados ao protocolo TCP.

O objetivo foi observar o estabelecimento de uma conexão por meio do processo conhecido como **Three-Way Handshake**.

Durante a análise, foram identificadas as três etapas do processo:

1. **SYN:** solicitação inicial de estabelecimento da conexão.
2. **SYN-ACK:** resposta do servidor confirmando o recebimento da solicitação.
3. **ACK:** confirmação final enviada pelo cliente.

**Resultados da investigação:**

| Etapa | Identificada |
|---|---|
| Pacotes TCP | Sim |
| Solicitação SYN | Sim |
| Resposta SYN-ACK | Sim |
| Confirmação ACK | Sim |

### Qual é a importância do Three-Way Handshake?

O estabelecimento da conexão TCP permite que os dispositivos sincronizem seus números de sequência e confirmem a disponibilidade para iniciar a comunicação.

Esse processo contribui para que os dados sejam transmitidos por uma conexão estabelecida, utilizando os mecanismos de confiabilidade oferecidos pelo TCP.

### Evidência 03 — Análise TCP

<!-- INSERIR PRINT 03: filtro tcp aplicado, destacando os pacotes SYN, SYN-ACK e ACK -->

![Análise do Three-Way Handshake](evidencias/analise-tcp.png)

## 4. Análise de TLS (Transport Layer Security)

Nesta etapa, foi aplicado o filtro `tls` para identificar pacotes relacionados à comunicação protegida por criptografia.

Durante a investigação, foram identificados:

- Pacotes TLS.
- Mensagem Client Hello.
- Informações relacionadas à negociação dos parâmetros de segurança.

O Client Hello representa uma das primeiras mensagens do handshake TLS. Nela, o cliente apresenta informações e parâmetros necessários para iniciar a negociação de uma conexão segura.

### Por que não é possível simplesmente ler o conteúdo de uma comunicação HTTPS?

O HTTPS utiliza mecanismos criptográficos para proteger os dados transmitidos entre o cliente e o servidor.

Durante o estabelecimento da comunicação, são negociadas chaves de sessão utilizadas para proteger o conteúdo transmitido.

Assim, mesmo que os pacotes sejam capturados e analisados por terceiros, o conteúdo protegido permanece ilegível sem as chaves necessárias para sua descriptografia.

### Qual é a importância do TLS?

O TLS desempenha um papel fundamental na segurança das comunicações, oferecendo três propriedades importantes:

- **Confidencialidade:** utiliza criptografia para impedir que terceiros sem autorização leiam os dados transmitidos.
- **Integridade:** permite detectar alterações indevidas nos dados durante a transmissão.
- **Autenticidade:** utiliza certificados digitais para ajudar a verificar a identidade do servidor e proteger contra falsificação de identidade.

### Evidência 04 — Análise TLS

<!-- INSERIR PRINT 04: filtro tls aplicado, mostrando o Client Hello e os detalhes do pacote -->

![Análise de pacotes TLS](evidencias/analise-tls.png)

## 5. Filtros utilizados na investigação

Durante a atividade, foram explorados filtros de exibição para facilitar a identificação e a análise dos protocolos.

| Filtro | Finalidade |
|---|---|
| `dns` | Exibe pacotes DNS. |
| `tcp` | Exibe pacotes TCP. |
| `tls` | Exibe pacotes TLS. |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Para identificar especificamente solicitações iniciais de conexão. |
| `ip.addr == SEU_IP` | Exibe pacotes envolvendo um endereço IP específico. |
| `tcp.port == 443` | Exibe pacotes TCP que utilizam a porta 443. |
| `dns.qry.name contains "example"` | Exibe consultas DNS que contenham o termo example. |

Os filtros permitiram restringir a visualização dos pacotes e facilitar a identificação das informações relevantes para cada etapa da investigação.

## 6. Conclusão

Este laboratório representou meu primeiro contato prático com a análise de tráfego de rede utilizando o Wireshark.

Ao longo da atividade, pude aplicar conceitos de redes de computadores e cibersegurança, identificando protocolos, examinando consultas DNS, observando o estabelecimento de conexões TCP e analisando informações relacionadas à negociação TLS.

Mais do que identificar pacotes, a experiência contribuiu para desenvolver uma compreensão inicial sobre como as comunicações acontecem e como ferramentas de análise de tráfego podem auxiliar no monitoramento, na investigação e na segurança de redes.

**Próximos passos:** aprofundar os conhecimentos em análise de pacotes, investigação de tráfego e identificação de comportamentos incomuns em redes.

---
