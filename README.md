Mini Projeto Arquiteto Decisor - Fase 4: Cloud & Microsserviços
📋 Visão Executiva
O Arquiteto Decisor é um sistema de suporte à decisão que evoluiu da implementação monolítica (Fase 3) para uma arquitetura de microsserviços distribuída em ambiente cloud. O projeto aplica padrões de resiliência, escalabilidade horizontal e comunicação assíncrona para garantir disponibilidade, performance e manutenibilidade em escala.

Estado Atual (Fase 4)
✅ Migrando de monólito para microsserviços
✅ Implementando resiliência com padrões distribuídos
✅ Infraestrutura cloud-native com escalabilidade automática
✅ Comunicação assíncrona e síncrona orquestrada
🏗️ Arquitetura de Containers (Diagrama C4)
graph TB
    User["👤 Usuário Final"]
    
    subgraph Cloud["☁️ Cloud Environment"]
        subgraph Gateway["API Gateway Layer"]
            ApiGw["API Gateway<br/>(Kong/AWS API Gateway)<br/>Roteamento • Rate Limiting<br/>Autenticação"]
        end
        
        subgraph Services["Microsserviços"]
            DecisionSvc["Decision Service<br/>(Core Logic)<br/>Python/FastAPI"]
            DataSvc["Data Service<br/>(Persistência)<br/>Node.js/Express"]
            NotifSvc["Notification Service<br/>(Async)<br/>Python/Celery"]
        end
        
        subgraph Async["Message Broker"]
            MQ["RabbitMQ / AWS SQS<br/>Fila de Mensagens<br/>Pub/Sub"]
        end
        
        subgraph Data["Data Layer"]
            DB1["PostgreSQL<br/>Decision DB"]
            DB2["MongoDB<br/>Logs & Analytics"]
            Cache["Redis<br/>Cache Distribuído"]
        end
        
        subgraph Resilience["Padrões de Resiliência"]
            CB["Circuit Breaker"]
            Bulkhead["Bulkhead Pattern"]
            Retry["Retry Logic"]
        end
        
        subgraph Observability["Observabilidade"]
            Logs["ELK Stack"]
            Metrics["Prometheus<br/>Grafana"]
            Trace["Jaeger<br/>Distributed Tracing"]
        end
    end
    
    User -->|HTTP/REST| ApiGw
    ApiGw -->|Roteamento| DecisionSvc
    ApiGw -->|Roteamento| DataSvc
    DecisionSvc -->|Eventos| MQ
    DataSvc -->|Eventos| MQ
    MQ -->|Consome| NotifSvc
    DecisionSvc -->|Query| DB1
    DataSvc -->|Query| DB2
    DecisionSvc -->|Cache| Cache
    
    DecisionSvc -.->|Monitora| Resilience
    DataSvc -.->|Monitora| Resilience
    NotifSvc -.->|Monitora| Resilience
    
    DecisionSvc -.->|Telemetria| Observability
    DataSvc -.->|Telemetria| Observability
    NotifSvc -.->|Telemetria| Observability
📚 Documentação Arquitetural
Architecture Decision Records (ADRs)
Cada decisão arquitetural está documentada e justificada:

ADR 0001 - Estratégia de Nuvem e Escalabilidade

Estratégia IaaS vs PaaS vs Serverless
Escalabilidade horizontal e vertical
Trade-offs e justificativa técnica
ADR 0002 - Padrões de Resiliência

Circuit Breaker, Bulkhead, Retry Pattern
Timeout e fallback strategies
Garantia de confiabilidade distribuída
ADR 0003 - Modelo de Comunicação

Comunicação síncrona (REST/gRPC) vs assíncrona (message queues)
Trade-offs de latência, consistência e acoplamento
Justificativa para cada padrão escolhido
Software Architecture Document (SAD)
O documento completo de arquitetura de software da Fase 4 está em:

SAD Fase 4 - Especificação arquitetural completa, padrões de design, componentes e integrações.
🚀 Como Executar o Projeto Localmente
Pré-requisitos
Docker & Docker Compose
Node.js 18+
Python 3.10+
Git
Instalação e Execução
1. Clonar o repositório
git clone https://github.com/pedroarthureis/mini-projeto.git
cd mini-projeto
2. Configurar variáveis de ambiente
cp .env.example .env
# Editar .env com suas credenciais
3. Subir os serviços com Docker Compose
docker-compose up -d
Isto iniciará:

API Gateway (porta 3000)
Decision Service (porta 5000)
Data Service (porta 5001)
RabbitMQ (porta 5672)
PostgreSQL (porta 5432)
MongoDB (porta 27017)
Redis (porta 6379)
Prometheus (porta 9090)
Grafana (porta 3000)
4. Verificar saúde dos serviços
# Testar API Gateway
curl http://localhost:3000/health

# Acessar Grafana
open http://localhost:3000
# Default: admin / admin
5. Executar testes
# Testes unitários
npm run test

# Testes de integração
npm run test:integration

# Coverage
npm run test:coverage
6. Parar os serviços
docker-compose down
📊 Stack Tecnológico
Camada	Tecnologia	Justificativa
API Gateway	Kong / AWS API Gateway	Roteamento robusto, rate limiting, autenticação
Backend	FastAPI (Python) + Express (Node.js)	Performance, ecosistema rich, comunidade ativa
Message Broker	RabbitMQ / AWS SQS	Resiliência, garantia de entrega, AMQP completo
Banco Dados	PostgreSQL + MongoDB	Relacional (transações) + NoSQL (flexibilidade)
Cache	Redis	Sub-millisecond latency, clustering automático
Observabilidade	Prometheus + Grafana + Jaeger	Stack open-source padrão, rastreamento distribuído
Orquestração	Kubernetes / Docker Compose	Escalabilidade automática, auto-healing, orchestration
🏅 Gold Plating
Artefatos extras que demonstram excelência técnica:

Veja a pasta gold-plating/ para automações, dashboards Grafana customizados e diagramas adicionais.
📖 Leitura Recomendada
Newman, S. (2015). Building Microservices
Richardson, C. (2018). Microservices Patterns
Newman, S. (2019). Release It! Design and Deploy Production-Ready Software
Humble, J. & Farley, D. (2010). Continuous Delivery
👥 Equipe
Arquitetura: Desenvolvido como parte da Fase 4 do Mini Projeto "Arquiteto Decisor"
Ciclo: 3ª Avaliação (Nota Livre)
📝 Licença
Este projeto é fornecido para fins educacionais.
