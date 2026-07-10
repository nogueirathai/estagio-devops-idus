# Desafio DevOps - Stack de Observabilidade Idus

Este repositório contém a solução para o desafio de estágio em DevOps proposto no processo seletivo da IDUS, propondo uma arquitetura conteinerizada para monitoramento e observabilidade de um microsserviço utilizando as melhores práticas de observabilidade.

## Tecnologias Utilizadas

- **Docker & Docker Compose:** Orquestração e conteinerização dos serviços.
- **Prometheus:** Coleta (scrape) e armazenamento de métricas em formato *time-series*.
- **Grafana:** Visualização de dados e construção de dashboards.
- **prom-http-simulator:** Aplicação geradora das métricas HTTP.

---

## Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- **Docker:** versão 20.10 ou superior
- **Docker Compose:** versão 1.29 ou superior
- **Git:** para clonar o repositório

Para verificar as versões instaladas:
```bash
docker --version
docker compose version
```

---

## Como subir a stack

A infraestrutura foi projetada para ser executada de forma simples e direta, exigindo apenas que você tenha o Docker e o Docker Compose instalados na sua máquina.

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/nogueirathai/estagio-devops-idus.git
   cd estagio-devops-idus
   ```

2. **Suba os containers:**
   ```bash
   sudo docker compose up -d
   ```

3. **Acesse os serviços via navegador:**
   - Simulador: `http://localhost:8080/metrics`
   - Prometheus: `http://localhost:9090`
   - Grafana: `http://localhost:3000` (Usuário: `admin` / Senha: `admin`)

4. **Para derrubar a stack:**
   ```bash
   sudo docker compose down
   ```

---

## Estrutura de Arquivos

```
estagio-devops-idus/
├── docker-compose.yml       # Definição dos containers e configurações
├── prometheus.yml           # Configuração do Prometheus
├── alerts.yml              # Regras de alertas
├── dashboardGRAFANA.png    # Screenshot do dashboard
└── README.md               # Este arquivo
```

### Descrição dos Arquivos

- **`docker-compose.yml`:** Define os três containers (Prometheus, Grafana e prom-http-simulator), mapeamento de portas, volumes, rede virtual interna (bridge) e configurações de healthchecks.
- **`prometheus.yml`:** Arquivo de configuração principal do Prometheus, definindo o alvo da coleta (o simulador) e o intervalo de scrape (15s).
- **`alerts.yml`:** Arquivo dedicado para a criação da regra de alerta de disponibilidade da aplicação (Target Down).

---

## Decisões Técnicas

A principal premissa na construção desta stack foi focar em **simplicidade, resiliência e evitar complexidades desnecessárias**, garantindo que o ambiente seja fácil de manter e reproduzir.

### 1. Coleta de Métricas: Scrape Direto vs. Grafana Alloy

Optei por configurar o scrape diretamente no Prometheus em vez de utilizar o Grafana Alloy como agente intermediário.

**Justificativa:** Como a arquitetura atual contempla a coleta de métricas de apenas um único microsserviço de forma local, introduzir o Alloy adicionaria uma nova camada de complexidade (mais um container, mais dependências, mais configurações) sem trazer benefícios imediatos. O Alloy é mais vantajoso em arquiteturas distribuídas com múltiplos agentes e/ou fontes de dados heterogêneas.

### 2. Resiliência com Healthchecks

Para garantir que a stack não apenas inicie, mas esteja operando corretamente, implementei Healthchecks no `docker-compose.yml` para todos os serviços. Isso permite observar a real saúde da aplicação e facilita o debugging em caso de problemas.

**Benefícios:**
- Detecta falhas de inicialização de forma automática
- Garante que dependências estão prontas antes do uso
- Facilita monitoramento e diagnóstico

### 3. Alertas via Código (IaC)

Foi configurado um alerta simples de "Target Down" para monitorar a disponibilidade do simulador. A decisão de criar este alerta diretamente em código (`alerts.yml` no Prometheus) em vez da interface do Grafana segue o princípio de Infraestrutura como Código (IaC), permitindo:

- Rastreabilidade e versionamento dos alertas
- Facilidade de reprodução do ambiente
- Automação e consistência

---

## Dificuldades Encontradas e Soluções

### Latência (Percentil 95) - Inconsistência de Unidades

**Problema:** Durante a construção do painel de *Latência (Percentil 95)* no Grafana, a consulta PromQL inicial não retornava dados ao utilizar a convenção padrão de `seconds`.

**Solução:** Ao analisar as métricas cruas expostas pela aplicação no `/metrics`, identifiquei que o simulador exportava o tempo de resposta nativamente em milissegundos (`http_request_duration_milliseconds`) em vez de segundos. A solução foi ajustar a consulta PromQL para trabalhar com a unidade real das métricas, removendo conversões desnecessárias e garantindo precisão nos cálculos.

**Aprendizado:** Sempre verificar as métricas brutas no endpoint `/metrics` antes de construir consultas complexas.

---

## Dashboard de Observabilidade

O dashboard foi construído no Grafana importando os dados do Prometheus e exibe as principais métricas de saúde da aplicação:

- **Taxa de Requisições:** Monitoramento do volume de requisições por segundo
- **Distribuição de Códigos HTTP (Status Codes):** Visualização da proporção de requisições bem-sucedidas vs. erros
- **Latência (Percentil 95):** Desempenho de resposta em milissegundos
- **Disponibilidade:** Status atual do simulador

![Dashboard de Métricas do Simulador](./dashboardGRAFANA.png)

---

## Troubleshooting

### Erro: "Permission denied" ao usar `docker compose`

**Solução:** Execute com `sudo` ou adicione seu usuário ao grupo docker:
```bash
sudo usermod -aG docker $USER
# Após isso, faça logout e login novamente
```

### Erro: "Port already in use"

**Solução:** Os serviços estão tentando usar portas já ocupadas. Modifique as portas no `docker-compose.yml`:
```yaml
ports:
  - "8081:8080"    # Simulador em porta 8081
  - "9091:9090"    # Prometheus em porta 9091
  - "3001:3000"    # Grafana em porta 3001
```

### Grafana não está acessível após iniciar

**Solução:** Verifique se o container está rodando:
```bash
sudo docker compose ps
sudo docker compose logs grafana
```

### Prometheus não está coletando métricas

**Solução:** Verifique se o simulador está rodando e acessível:
```bash
curl http://localhost:8080/metrics
```

Se o endpoint não responder, verifique os logs:
```bash
sudo docker compose logs prom-http-simulator
```

---

## Próximos Passos

Para expandir e melhorar esta stack de observabilidade, considere:

1. **Adicionar mais datasources:** Integrar logs (Loki) e traces (Jaeger) para observabilidade completa
2. **Alertas avançados:** Implementar notificações via Slack, Email ou PagerDuty
3. **Persistência de dados:** Configurar volumes nomeados para retenção de dados entre reinicializações
4. **Escalabilidade:** Implementar múltiplas instâncias do simulador e load balancing
5. **Segurança:** Adicionar autenticação e HTTPS nos serviços

---

## Licença

Este projeto foi desenvolvido como parte do processo seletivo de estágio em DevOps da IDUS.
