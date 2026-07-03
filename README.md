# Estudo Aplicado: Protocolos de Rede em Aplicações Web Distribuídas

## Sumário Executivo

Este documento apresenta um estudo aprofundado sobre os principais protocolos de rede utilizados em arquiteturas cliente-servidor distribuídas. O foco está no funcionamento fundamental de cada protocolo, sua estrutura, mecanismos de operação e aplicabilidade geral em sistemas web modernos. As análises são fundamentadas em especificações técnicas e práticas consolidadas.

---

## 1. Introdução aos Protocolos de Rede

### 1.1 O Modelo OSI e Camadas de Rede

A comunicação em redes de computadores é organizada em sete camadas conforme o modelo OSI (Open Systems Interconnection):

1. **Física**: Cabos, sinais elétricos
2. **Enlace**: Frames, MAC addresses (Ethernet, Wi-Fi)
3. **Rede**: Roteamento, endereçamento IP
4. **Transporte**: TCP, UDP, controle de fluxo
5. **Sessão**: Gerenciamento de diálogos
6. **Apresentação**: Criptografia, compressão
7. **Aplicação**: HTTP, DNS, SMTP, FTP

Os protocolos estudados neste documento operam principalmente nas camadas 4 (Transporte) e 7 (Aplicação).

### 1.2 Comunicação Cliente-Servidor

A maioria das aplicações web segue o modelo cliente-servidor:
- **Cliente**: Inicia a comunicação, envia requisições
- **Servidor**: Aguarda conexões, responde requisições
- **Rede**: Meio de comunicação entre cliente e servidor

Este modelo requer protocolos confiáveis e eficientes para transportar dados entre as partes.

---

## 2. Protocolo HTTP/HTTPS: Requisição-Resposta na Camada de Aplicação

### 2.1 Fundamentação do HTTP

O HTTP (HyperText Transfer Protocol) é um protocolo de camada de aplicação (camada 7) baseado no paradigma requisição-resposta. Funciona sobre TCP/IP e foi originalmente projetado para transferir documentos hipertexto, mas evoluiu para suportar a transferência de qualquer tipo de recurso.

**Características Fundamentais**:

- **Stateless**: Cada requisição é processada independentemente. O servidor não mantém estado sobre requisições anteriores do mesmo cliente.
- **Sem Conexão Persistente (HTTP/1.1)**: Após cada requisição-resposta, a conexão TCP é encerrada, exigindo nova conexão para requisições subsequentes.
- **Métodos HTTP**: Definem a ação desejada sobre um recurso.
  - **GET**: Recupera dados (idempotente, seguro)
  - **POST**: Envia dados para criar recursos (não-idempotente)
  - **PUT**: Substitui um recurso completamente
  - **PATCH**: Modifica parcialmente um recurso
  - **DELETE**: Remove um recurso
  - **HEAD**: Como GET, mas sem corpo na resposta
  - **OPTIONS**: Descreve opções de comunicação do recurso

**Estrutura de uma Requisição HTTP**:

```
[Método] [URI] [Versão HTTP]
[Headers]
[Corpo - opcional]

Exemplo:
GET /api/projects HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
```

**Estrutura de uma Resposta HTTP**:

```
[Versão HTTP] [Código de Status] [Descrição]
[Headers]
[Corpo - opcional]

Exemplo:
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 150

{"data": [...]}
```

### 2.2 Códigos de Status HTTP

Os códigos de status informam o resultado do processamento da requisição:

- **1xx (Informação)**: 100 Continue, 101 Switching Protocols
- **2xx (Sucesso)**: 200 OK, 201 Created, 204 No Content
- **3xx (Redirecionamento)**: 301 Moved Permanently, 302 Found, 304 Not Modified
- **4xx (Erro do Cliente)**: 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
- **5xx (Erro do Servidor)**: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

### 2.3 Headers HTTP

Headers são pares chave-valor que transmitem metadados sobre a requisição ou resposta:

**Headers Comuns em Requisições**:
- `Host`: Domínio do servidor
- `User-Agent`: Identifica o cliente (navegador, aplicação)
- `Content-Type`: Tipo de dados no corpo
- `Accept`: Tipos de dados aceitos na resposta
- `Authorization`: Credenciais de autenticação
- `Cookie`: Dados de sessão armazenados no cliente

**Headers Comuns em Respostas**:
- `Content-Type`: Tipo de dados no corpo
- `Content-Length`: Tamanho do corpo em bytes
- `Set-Cookie`: Solicita ao cliente armazenar dados
- `Cache-Control`: Instrui sobre caching
- `Access-Control-Allow-Origin`: CORS - permite requisições de outras origens

### 2.4 HTTPS: HTTP sobre TLS/SSL

HTTPS é HTTP combinado com criptografia TLS (Transport Layer Security) ou seu predecessor SSL (Secure Sockets Layer).

**Diferenças Principais**:

| Aspecto | HTTP | HTTPS |
|---------|------|-------|
| Porta padrão | 80 | 443 |
| Criptografia | Não | Sim (TLS 1.2 ou 1.3) |
| Certificado | Não necessário | Obrigatório (X.509) |
| Performance | Ligeiramente mais rápido | Overhead de handshake TLS |
| Segurança de dados | Visível em texto plano | Criptografada |
| Autenticação servidor | Não | Sim (via certificado) |
| Integridade de dados | Não verificada | Verificada via HMAC |

**Processo de Handshake TLS**:

```
1. Client Hello: Cliente envia versão TLS, cipher suites suportados
2. Server Hello: Servidor escolhe versão TLS e cipher suite
3. Certificate: Servidor envia seu certificado X.509
4. Server Key Exchange: Servidor envia chave pública
5. Server Hello Done: Servidor sinaliza fim de handshake
6. Client Key Exchange: Cliente envia chave de sessão criptografada
7. Change Cipher Spec: Ambas partes trocam para cifra acordada
8. Finished: Ambas partes verificam integridade do handshake
```

Após handshake, todos os dados trafegam criptografados.

### 2.5 Vantagens e Limitações do HTTP

**Vantagens**:
- Simples de implementar e entender
- Amplamente suportado por navegadores e servidores
- Adequado para operações CRUD
- Fácil de cachear
- Stateless facilita escalabilidade horizontal

**Limitações**:
- Latência de conexão: Cada requisição requer novo TCP handshake (em HTTP/1.1)
- Overhead de headers: Headers são enviados em cada requisição
- Não ideal para comunicação em tempo real
- Polling necessário para atualizações (desperdício de banda)
- Não mantém conexão aberta entre requisições

---

## 3. Protocolo TCP/IP: Camada de Transporte

### 3.1 TCP (Transmission Control Protocol): Fundamentação

O TCP é um protocolo da camada de transporte (camada 4 do modelo OSI) que fornece uma comunicação confiável entre aplicações em hosts diferentes. Diferentemente do UDP, que é orientado a datagramas, o TCP oferece um stream de dados contínuo e confiável.

**Características Principais do TCP**:

- **Orientado à Conexão**: Estabelece conexão antes de transferir dados
- **Confiabilidade**: Garante entrega de todos os dados na ordem correta
- **Controle de Fluxo**: Evita que o transmissor sobrecarregue o receptor
- **Detecção de Erros**: Usa checksums para detectar corrupção de dados
- **Retransmissão Automática**: Detecta e retransmite pacotes perdidos
- **Sequenciamento**: Numera pacotes para garantir ordenação

### 3.2 Processo de Conexão TCP: Three-Way Handshake

Toda comunicação TCP começa com um handshake de três etapas:

**Etapa 1 - SYN (Synchronize)**:
O cliente envia um pacote ao servidor com a flag SYN definida, incluindo seu número de sequência inicial (ISN - Initial Sequence Number). Este pacote é pequeno (40 bytes).

**Etapa 2 - SYN-ACK (Synchronize-Acknowledge)**:
O servidor responde com um pacote contendo sua própria flag SYN e reconhecendo o número de sequência do cliente com um ACK. O servidor escolhe seu próprio ISN.

**Etapa 3 - ACK (Acknowledgment)**:
O cliente envia um pacote final reconhecendo o SYN do servidor. A partir deste ponto, ambas as partes consideram a conexão estabelecida e podem enviar dados.

Este handshake garante que ambas as partes estão prontas para comunicação e sincroniza números de sequência para rastreamento de dados.

### 3.3 Transmissão de Dados TCP

Após o handshake, o TCP mantém a conexão aberta enquanto houver dados para transmitir. Cada pacote contém:

- **Número de Sequência**: Identifica a posição do primeiro byte nos dados
- **Número de Reconhecimento (ACK)**: Confirma até qual byte foi recebido com sucesso
- **Tamanho da Janela**: Informa quantos bytes podem ser enviados sem aguardar ACK
- **Flags**: SYN, ACK, FIN, RST, PSH, URG
- **Checksum**: Detecta corrupção de dados

**Controle de Fluxo**:
O TCP implementa um sistema baseado em janelas (window-based flow control). O receptor informa seu tamanho de janela disponível, controlando a taxa de envio do transmissor.

### 3.4 Encerramento da Conexão TCP: Four-Way Handshake

Quando um dos lados deseja encerrar a conexão:

1. O cliente envia FIN indicando que não tem mais dados
2. O servidor reconhece com ACK
3. O servidor envia seu próprio FIN
4. O cliente reconhece com ACK final

Durante este processo, o TCP aguarda o `TIME_WAIT` (normalmente 2 minutos) para garantir que todos os pacotes foram processados antes de liberar a porta.

### 3.5 Comparação com UDP

| Aspecto | TCP | UDP |
|--------|-----|-----|
| Conexão | Orientado à conexão | Sem conexão |
| Confiabilidade | Garantida | Não garantida |
| Ordenação | Garantida | Não garantida |
| Velocidade | Mais lento | Mais rápido |
| Overhead | Maior | Menor |
| Uso | Dados críticos | Tempo real |

---

## 4. JWT (JSON Web Tokens): Mecanismo de Autenticação

### 4.1 Conceitos Fundamentais de JWT

JWT é um padrão aberto (RFC 7519) para transmitir informações de forma segura entre partes como um objeto JSON. Diferentemente de sessões tradicionais que requerem armazenamento no servidor, JWT utiliza tokens auto-contidos que podem ser verificados sem consulta ao servidor (stateless).

**Componentes de um JWT**:

Um JWT consiste em três partes separadas por pontos (.), cada uma codificada em Base64URL:

1. **Header**: Contém informações sobre o token (tipo e algoritmo de assinatura)
2. **Payload**: Contém as informações do usuário (claims)
3. **Signature**: Garante que o token não foi modificado

### 4.2 Processo de Geração e Validação

**Geração**:
1. Combina header e payload
2. Codifica ambos em Base64URL
3. Cria uma assinatura HMAC (ou RSA) usando uma chave secreta
4. Concatena as três partes com pontos

**Validação**:
1. Divide o token nas três partes
2. Recria a assinatura usando a chave secreta
3. Compara assinatura recriada com a assinatura recebida
4. Se coincidirem, o token é válido e não foi modificado
5. Verifica data de expiração

### 4.3 Claims Comuns

Um JWT pode conter qualquer número de claims (informações):

- **sub (subject)**: Identificador único do usuário
- **iat (issued at)**: Timestamp de quando o token foi criado
- **exp (expiration time)**: Timestamp de expiração
- **iss (issuer)**: Quem emitiu o token
- **aud (audience)**: Destinatários pretendidos
- **Claims customizados**: Email, role, permissões, etc.

### 4.4 Vantagens de JWT

- **Stateless**: Servidor não precisa armazenar sessão
- **Escalável**: Funciona bem em arquiteturas distribuídas
- **Seguro**: Criptograficamente assinado
- **Compacto**: Adequado para URLs ou headers
- **Cross-domain**: Funciona bem em CORS

### 4.5 Limitações de JWT

- Token revogação é complexa (não há logout instantâneo)
- Tokens grandes aumentam overhead de rede
- Se a chave secreta vazar, todos os tokens ficam comprometidos
- Payload é apenas codificado, não criptografado (nunca armazene dados sensíveis)

---

## 5. DNS (Domain Name System): Resolução de Nomes

### 5.1 Fundamentação Técnica

DNS é um sistema hierárquico que traduz nomes de domínio legíveis em endereços IP numéricos. Funciona em portas UDP e TCP 53 (UDP para queries normais, TCP para transferências de zona e queries grandes).

### 5.2 Arquitetura Hierárquica do DNS

O DNS organiza-se em uma estrutura em árvore com diferentes níveis:

**Root Nameservers (.)**: O topo da hierarquia. Existem 13 servidores root distribuídos globalmente. Quando um resolver não conhece um domínio, consulta um root nameserver.

**Top-Level Domain (TLD) Servers (.com, .org, .br)**: Gerenciam domínios de primeiro nível. VeriSign gerencia .com, .net, etc.

**Authoritative Nameservers**: Servidores específicos de cada domínio que contêm os registros reais (A, AAAA, MX, CNAME, etc.).

**Recursive Resolvers**: Intermediários que consultam a hierarquia em nome do cliente. Normalmente fornecidos pelo ISP ou serviços como Google (8.8.8.8).

### 5.3 Tipos de Registros DNS

- **A Record**: Mapeia nome de domínio para endereço IPv4
- **AAAA Record**: Mapeia nome para endereço IPv6
- **MX Record**: Especifica servidores de email para um domínio
- **CNAME Record**: Alias de um domínio para outro
- **TXT Record**: Registros de texto (SPF, DKIM, etc.)
- **NS Record**: Aponta para nameservers de um domínio
- **SOA Record**: Informações de autoridade sobre a zona
- **PTR Record**: Resolução reversa de IP para nome

### 5.4 Processo de Resolução DNS

**Etapa 1 - Cliente Consulta Resolver Local**:
O cliente (navegador) faz uma query ao resolver recursivo, geralmente do ISP ou um serviço público.

**Etapa 2 - Resolver Consulta Root Nameserver**:
O resolver recursivo consulta um dos root nameservers. Este responde com endereço do TLD nameserver.

**Etapa 3 - Resolver Consulta TLD Nameserver**:
O resolver consulta o TLD nameserver (.com, .br, etc.). Este responde com endereço do nameserver autoritário.

**Etapa 4 - Resolver Consulta Authoritative Nameserver**:
O resolver consulta o nameserver autoritário do domínio. Este responde com o endereço IP solicitado.

**Etapa 5 - Resposta Retorna ao Cliente**:
O resolver retorna o endereço IP ao cliente, que pode agora conectar ao servidor.

### 5.5 Caching e TTL

Para melhorar performance, DNS utiliza caching em múltiplos níveis:

- **Client-side Cache**: Navegador armazena resoluções recentes
- **Resolver Cache**: ISP armazena resultados
- **Nameserver Cache**: Servidores armazenam informações
- **TTL (Time To Live)**: Define quanto tempo um registro pode ser cacheado

Um TTL baixo (300 segundos) facilita mudanças rápidas mas aumenta carga. Um TTL alto (86400 segundos) melhora performance mas dificulta atualizações.

---

## 6. Protocolo IP: Camada de Rede

### 6.1 IPv4: Protocolo Internet Versão 4

IPv4 é o protocolo de camada de rede (camada 3) que fornece roteamento e endereçamento de dados através da internet.

**Estrutura de um Endereço IPv4**:
Dividido em 4 octetos (0-255), representado em notação decimal com pontos:

```
192.168.1.1
│   │   │  └─ Quarto octeto
│   │   └───── Terceiro octeto
│   └───────── Segundo octeto
└───────────── Primeiro octeto
```

**Classes de Endereços**:
- **Classe A** (1-126.x.x.x): 16 milhões de hosts por rede
- **Classe B** (128-191.x.x.x): 65 mil hosts por rede
- **Classe C** (192-223.x.x.x): 254 hosts por rede
- **Classe D** (224-239.x.x.x): Multicast
- **Classe E** (240-255.x.x.x): Reservado

**Endereços Privados** (RFC 1918):
- 10.0.0.0 - 10.255.255.255
- 172.16.0.0 - 172.31.255.255
- 192.168.0.0 - 192.168.255.255

Estes não são roteáveis na internet pública, apenas em redes privadas.

### 6.2 Subnetting e CIDR

**Subnet Mask**: Define qual parte do IP é a rede e qual é o host.

Exemplo: 192.168.1.0/24
- /24 significa 24 bits para rede, 8 bits para hosts
- Máscara: 255.255.255.0
- Rede: 192.168.1.0
- Broadcast: 192.168.1.255
- Hosts: 192.168.1.1 a 192.168.1.254

### 6.3 Roteamento

O IP fornece mecanismo de roteamento que determina o caminho dos pacotes através da internet. Cada roteador mantém uma tabela de roteamento que indica para qual interface enviar pacotes baseado no destino IP.

**Roteamento Estático**: Administrativamente configurado

**Roteamento Dinâmico**: Protocolos como BGP, OSPF descobrem rotas automaticamente

### 6.4 IPv6: Protocolo Internet Versão 6

IPv6 foi desenvolvido para resolver a exaustão de endereços IPv4. Oferece:

- Espaço de endereçamento 128-bit (3.4 × 10³⁸ endereços)
- Headers simplificados
- Suporte nativo a IPsec
- Melhor suporte a mobilidade

Endereços IPv6 representados em hexadecimal:
```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
Comprimido: 2001:db8:85a3::8a2e:370:7334
```

---

## 7. Considerações de Segurança em Protocolos de Rede

### 7.1 Princípios Fundamentais de Segurança

Toda comunicação de rede enfrenta ameaças potenciais. Os três princípios de segurança são:

- **Confidencialidade**: Dados não podem ser lidos por terceiros não autorizados
- **Integridade**: Dados não podem ser modificados sem detecção
- **Autenticidade**: Origem e destino dos dados podem ser verificados

### 7.2 CORS (Cross-Origin Resource Sharing)

CORS é um mecanismo que permite navegadores acessarem recursos de origens diferentes da página atual.

**Problema**: Um script em example.com não pode fazer requisições para api.example.net por padrão (política Same-Origin).

**Solução**: Servidor indica quais origens são permitidas usando headers HTTP:

- `Access-Control-Allow-Origin`: Especifica origens permitidas
- `Access-Control-Allow-Methods`: HTTP methods permitidos (GET, POST, etc.)
- `Access-Control-Allow-Headers`: Headers que cliente pode enviar
- `Access-Control-Max-Age`: Quanto tempo cache o preflight

**Preflight Request**:
Para requisições complexas, navegador envia OPTIONS antes da requisição real para verificar permissões.

### 7.3 Autenticação e Autorização

**Autenticação**: Verificar identidade do usuário (quem é?)

**Autorização**: Verificar se usuário tem permissão (o que pode fazer?)

Métodos comuns:
- **Basic Auth**: Username:password em Base64
- **Bearer Token**: JWT ou OAuth tokens
- **API Keys**: Chaves privadas para aplicações
- **OAuth 2.0**: Delegação de autenticação

### 7.4 Rate Limiting

Protege servidores contra abuso limitando requisições por cliente:

- Por IP address
- Por usuário autenticado
- Por endpoint específico

Exemplo: Máximo 100 requisições por minuto por IP.

Resposta quando limite é excedido: HTTP 429 Too Many Requests

### 7.5 IPsec (IP Security Protocol)

Protocolo de segurança para camada de rede que fornece:

- Criptografia de dados IP (ESP - Encapsulating Security Payload)
- Autenticação de origem (AH - Authentication Header)
- Troca segura de chaves (IKE - Internet Key Exchange)

Funciona em dois modos:
- **Transport Mode**: Apenas payload é criptografado
- **Tunnel Mode**: IP header inteiro é criptografado (usado em VPNs)

---

## 8. Diagrama Geral da Pilha de Protocolos

Os protocolos de rede organizam-se em camadas conforme o modelo OSI. Cada camada fornece serviços à camada acima:

```
┌─────────────────────────────────────────────────────┐
│ Camada 7 - Aplicação                                │
│ HTTP/HTTPS, DNS, SMTP, FTP, SSH                     │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 6 - Apresentação                             │
│ Criptografia, Compressão, Conversão de Dados        │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 5 - Sessão                                   │
│ Gerenciamento de Diálogos                           │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 4 - Transporte                               │
│ TCP, UDP, SCTP, DCCP                                │
│ Confiabilidade, Controle de Fluxo, Multiplexação   │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 3 - Rede                                     │
│ IP (v4/v6), ICMP, IGMP, IPsec                       │
│ Roteamento, Endereçamento, Forwarding               │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 2 - Enlace                                   │
│ Ethernet, PPP, Wi-Fi (802.11), MAC Addressing      │
└─────────────────────────────────────────────────────┘
              ▲                         ▼
┌─────────────────────────────────────────────────────┐
│ Camada 1 - Física                                   │
│ Cabos, Radiofrequência, Conversão Elétrica          │
└─────────────────────────────────────────────────────┘
```

---

## 9. Comparação e Seleção de Protocolos

Diferentes protocolos são otimizados para diferentes cenários. A escolha depende dos requisitos:

**Para Dados Críticos e Confiáveis**:
- TCP: Garante entrega ordenada
- HTTPS: Criptografa dados
- TLS: Autenticação e integridade

**Para Comunicação em Tempo Real**:
- UDP: Baixa latência, tolerante a perda
- RTP (Real-time Transport Protocol): Mídia em streaming
- QUIC: Versão mais rápida do HTTP

**Para Escalabilidade Horizontal**:
- HTTP: Stateless, fácil de distribuir
- REST API: Separação cliente-servidor
- Microserviços: Protocolo agnóstico

**Para Comunicação Interna/Backend**:
- gRPC: RPC binário, alta performance
- Message Queues: Desacoplamento de serviços
- Apache Kafka: Streaming de eventos

---

## 10. Futuro dos Protocolos de Rede

### 10.1 HTTP/3 e QUIC

QUIC (Quick UDP Internet Connections) é um protocolo de transporte que melhora sobre TCP:

- Baseia-se em UDP (menor latência)
- Suporta multiplexing melhorado
- Reconexão rápida sem handshake
- Incorporado no HTTP/3

### 10.2 IPv6 Adoção Crescente

Conforme IPv4 se esgota, IPv6 é progressivamente adotado:

- Maior espaço de endereços
- Suporte nativo a mobilidade
- Segurança aprimorada

### 10.3 Edge Computing e Local-first

Tendência de processar dados mais próximo ao cliente:

- Reduz latência de rede
- Menos dependência de conectividade centralizada
- Protocolos mesh para comunicação descentralizada

---

## Referências Técnicas

[1] IETF RFC 7230 - Hypertext Transfer Protocol (HTTP/1.1): Message Syntax and Routing

[2] IETF RFC 7540 - Hypertext Transfer Protocol Version 2 (HTTP/2)

[3] IETF RFC 8446 - The Transport Layer Security (TLS) Protocol Version 1.3

[4] IETF RFC 793 - Transmission Control Protocol

[5] IETF RFC 768 - User Datagram Protocol

[6] IETF RFC 7519 - JSON Web Token (JWT)

[7] IETF RFC 1035 - Domain Names - Implementation and Specification

---

## Apêndice: Ferramentas de Diagnóstico e Monitoramento

### Monitoramento de Conexões TCP

```bash
# Listar todas as conexões TCP ativas
netstat -tunap | grep ESTABLISHED

# Monitorar em tempo real
ss -t -a

# Ver histórico de conexões
netstat -t -n | tail -20
```

### Análise de Tráfego HTTP

```bash
# Fazer requisição com detalhes de headers
curl -v https://example.com/api/data

# Seguir redirecionamentos
curl -L https://example.com

# Enviando dados POST
curl -X POST -H "Content-Type: application/json" \
  -d '{"name":"John"}' \
  https://example.com/api/users

# Ver apenas headers de resposta
curl -I https://example.com
```

### Testes de Latência e Conectividade

```bash
# Medir latência ICMP para um host
ping -c 4 example.com

# Traceroute - ver saltos entre cliente e servidor
traceroute example.com

# Medir tempo total de conexão
curl -w "Time connect: %{time_connect}s\nTime total: %{time_total}s\n" \
  -o /dev/null -s https://example.com
```

### Análise de Protocolos de Rede

```bash
# Capturar tráfego TCP na interface local
tcpdump -i lo -n 'tcp port 3000'

# Filtrar apenas requisições HTTPS
tcpdump -i any -n 'tcp port 443'

# Salvar captura em arquivo pcap
tcpdump -i any -w traffic.pcap 'tcp'

# Ler arquivo pcap
tcpdump -r traffic.pcap
```

### Testes DNS

```bash
# Resolver nome de domínio
nslookup example.com

# Query DNS com mais detalhes
dig example.com

# Reversa - descobrir nome a partir de IP
dig -x 8.8.8.8

# Traçar resolver chain
dig +trace example.com
```

### Testes de Carga e Performance

```bash
# Apache Bench - 100 requisições, concorrência 10
ab -n 100 -c 10 https://example.com/

# Wrk - teste de performance com threads
wrk -t12 -c400 -d30s https://example.com/

# Medir taxa de transferência
iperf3 -c server.com -P 10 -t 30
```

### Monitoramento de Tráfego em Tempo Real

```bash
# Iftop - visualiza largura de banda por conexão
iftop -i eth0

# Nethogs - agrupa tráfego por processo
nethogs eth0

# Vnstat - histórico de uso de banda
vnstat -h

# Monitorar tráfego TCP específico
ss -t -a | grep ESTAB
```

### Diagnóstico de Problemas de Rede

```bash
# Verificar rota para um destino
ip route get 8.8.8.8

# Testar resolução DNS recursiva
dig +norecurse example.com

# Verificar certificado SSL/TLS
openssl s_client -connect example.com:443

# Validar HTTPS
curl --insecure -v https://example.com 2>&1 | grep "certificate"

# Encontrar porta aberta mais rápido
nc -zv example.com 80 443 3000
```

---

**Documento preparado como estudo técnico sobre protocolos de rede.**

**Data: 19/06/2026**  
**Versão: 2.0**
