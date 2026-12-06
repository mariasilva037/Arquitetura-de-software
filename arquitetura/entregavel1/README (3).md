# Diagrama de Componentes UML – iFood (fluxo de pedido de comida)

**Disciplina:** Arquitetura de software  |  **Aluna:** Maria Eduarda Soares da Silva

![Diagrama de Componentes do iFood](diagrama/diagrama-componentes-ifood.png)

> Arquivos em `diagrama/`: `.png` e `.svg` (exportados) e `.drawio` (editável em [draw.io](https://draw.io)).

---

## Parte 1 – Escopo e Componentes

**Sistema escolhido:** iFood
**Escopo:** apenas o fluxo de **pedido de comida**: o cliente escolhe um restaurante, faz o pedido, paga, o restaurante prepara e um entregador leva. Ficam de fora cadastro de usuários, cupons, avaliações e relatórios.

| Componente | Responsabilidade |
|---|---|
| **App Cliente** | Permite ao cliente buscar restaurantes, montar o carrinho, fazer o pedido e acompanhá-lo. |
| **App Restaurante** | Recebe os pedidos novos, permite aceitar/recusar e informar que o pedido está pronto. |
| **App Entregador** | Recebe corridas de entrega, mostra a rota e atualiza o status da entrega. |
| **Load Balancer** | Distribui as requisições entre as instâncias do API Gateway, evitando sobrecarga. |
| **API Gateway** | Ponto único de entrada: autentica a requisição e a roteia ao serviço correto. |
| **Serviço de Catálogo** | Fornece restaurantes, cardápios e preços. |
| **Serviço de Pedidos** | Cria o pedido, controla seu status (criado, pago, em preparo, entregue) e coordena o fluxo. |
| **Serviço de Pagamentos** | Valida o cartão e confirma a cobrança junto ao gateway de pagamento externo. |
| **Serviço de Entregas** | Escolhe e aloca um entregador quando o pedido fica pronto. |
| **Serviço de Notificações** | Envia push/SMS ao cliente, restaurante e entregador a cada mudança de status. |
| **Cache (Redis)** | Guarda resultados de consultas frequentes (cardápios) para respostas rápidas. |
| **Fila de Eventos** | Transporta eventos entre serviços de forma assíncrona (ex.: "pedido pago"). |
| **BD Pedidos (Primário)** | Armazena os pedidos (escrita e leitura). |
| **BD Pedidos (Réplica)** | Cópia em standby do banco primário, assume em caso de falha. |
| **Gateway de Pagamento** _(externo)_ | Sistema de terceiros que processa a cobrança no cartão. |

## Parte 2 – O Diagrama

Cada parte é um componente UML (`«component»`). As setas tracejadas são **dependências**: partem de quem consome e apontam para quem fornece a interface, com o protocolo indicado (`«HTTPS»`, `«REST»`, `«SQL»`). Os componentes em laranja são de infraestrutura/escala; em roxo, sistemas externos.

## Parte 3 – Desafio

### Componentes de infraestrutura adicionados
- **Load Balancer** na frente do API Gateway.
- **Cache (Redis)** ligado ao Serviço de Catálogo.
- **Fila de Eventos** para comunicação assíncrona entre serviços.

### Fluxo de uma ação: "Fazer Pedido"
O usuário clica em **"Fazer Pedido"** no **App Cliente**, que envia uma requisição HTTPS ao **Load Balancer**. Ele a encaminha a uma instância do **API Gateway**, que autentica o usuário e roteia a chamada para o **Serviço de Pedidos**. Este grava o pedido no **BD de Pedidos (Primário)**, que replica os dados para a **Réplica**, e chama o **Serviço de Pagamentos** via REST. O Serviço de Pagamentos pede a cobrança ao **Gateway de Pagamento externo** e devolve a confirmação. Com o pagamento aprovado, o Serviço de Pedidos publica o evento "pedido pago" na **Fila de Eventos**. O **Serviço de Notificações** consome o evento e avisa o restaurante, que aceita o pedido pelo **App Restaurante**. Quando o pedido fica pronto, o **Serviço de Entregas** aloca um entregador e o **App Entregador** recebe a corrida. A cada mudança de status, o cliente é notificado.

### Bônus – Ponto Único de Falha (SPOF)
No diagrama, o **BD de Pedidos** está destacado em vermelho com a marcação **SPOF**: se ele ficasse único e caísse, nenhum pedido poderia ser criado ou consultado. A **solução visual** é a **Réplica (verde)**, ligada ao primário por uma seta de replicação. Se o primário falhar, a réplica é promovida (failover automático) e o sistema continua funcionando. O mesmo raciocínio vale para o Load Balancer e o API Gateway, que em produção rodam com várias instâncias.

## Parte 4 – Reflexão

**Qual a importância de desenhar a arquitetura antes de codificar? Como o diagrama ajuda na comunicação com os stakeholders?**

A arquitetura é a **planta de uma casa**: ninguém começa a levantar paredes sem saber onde ficam a cozinha, a rede elétrica e as colunas de sustentação. Desenhar antes de codificar **evita retrabalho**, porque erros de divisão de responsabilidades custam pouco no papel e muito caro no código pronto. Também **alinha o entendimento de todos**: a equipe concorda sobre quem faz o quê e como as partes se comunicam, o que permite dividir o trabalho sem conflitos. Por fim, ajuda a **prever problemas de escala**, como gargalos, pontos únicos de falha e a necessidade de cache ou balanceamento, antes que eles apareçam em produção.

O diagrama de componentes é uma **linguagem comum**. Para a equipe técnica, ele define fronteiras e interfaces entre os módulos. Para investidores e gerentes, mostra em alto nível o que o sistema faz, onde estão os riscos e onde está o custo (por exemplo, por que investir em réplica de banco ou em balanceamento). Assim, decisões de prazo, orçamento e prioridade podem ser discutidas com base em algo visual, sem exigir conhecimento de código.

## Como visualizar
Abra `diagrama/diagrama-componentes-ifood.png` (ou `.svg`/`.pdf`). Para editar, importe o arquivo `.drawio` em https://draw.io.
