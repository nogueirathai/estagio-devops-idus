# Desafio DevOps - Stack de Observabilidade Idus

Este repositório contém a solução para o desafio de estágio em DevOps proposto no processo seletivo da IDUS, propondo uma arquitetura conteinerizada para monitoramento e observabilidade de um microsserviço simulado. O ambiente de desenvolvimento utilizado foi o *VS Code*, com o versionamento e hospedagem do código mantidos no *GitHub*.

## Tecnologias Utilizadas

* **Docker & Docker Compose:** Orquestração e conteinerização dos serviços.
* **Prometheus:** Coleta (scrape) e armazenamento de métricas em formato *time-series*.
* **Grafana:** Visualização de dados e construção de dashboards.
* **prom-http-simulator:** Aplicação geradora das métricas HTTP.

---

## Como subir a stack

A infraestrutura foi projetada para ser executada de forma simples e direta, exigindo apenas que você tenha o Docker e o Docker Compose instalados na sua máquina.

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/nogueirathai/estagio-devops-idus.git
   cd estagio-devops-idus


2. **Suba os containers:**
```bash
sudo docker compose up -d


3. **Acesse os serviços via navegador:**
* **Simulador:** `http://localhost:8080/metrics`
* **Prometheus:** `http://localhost:9090`
* **Grafana:** `http://localhost:3000` (Usuário: `admin` / Senha: `admin`)


Para derrubar a stack, utilize o comando `sudo docker compose down`.


Divisão de Arquivos

Para manter a organização e seguir o princípio de Infraestrutura como Código (IaC), o projeto foi dividido nos seguintes arquivos:

* `docker-compose.yml`: Define os três containers, mapeamento de portas, volumes, a rede virtual interna (`bridge`) e as configurações de *healthchecks*.
* `prometheus.yml`: Arquivo de configuração principal do Prometheus, definindo o alvo da coleta (o simulador) e o intervalo de *scrape* (15s).
* `alerts.yml`: Arquivo dedicado para a criação da regra de alerta de disponibilidade da aplicação (Target Down).

---

Decisões Técnicas

A principal premissa na construção desta stack foi focar em **simplicidade, resiliência e evitar complexidades desnecessárias**, garantindo que o ambiente seja fácil de manter e reproduzir.

1. Coleta de Métricas: Scrape Direto vs. Grafana Alloy

Optei por configurar o scrape diretamente no Prometheus em vez de utilizar o Grafana Alloy como agente intermediário.
**Justificativa:** Como a arquitetura atual contempla a coleta de métricas de apenas um único microsserviço de forma local, introduzir o Alloy adicionaria uma nova camada de complexidade (mais um container e sintaxes adicionais) sem um benefício prático imediato que justificasse o consumo extra de recursos. O modelo de *pull* nativo do Prometheus atende perfeitamente à demanda atual com excelência e simplicidade.

2. Resiliência com Healthchecks

Para garantir que a stack não apenas inicie, mas esteja operando corretamente, implementei Healthchecks no `docker-compose.yml` para todos os serviços. Isso permite observar a real saúde da aplicação de forma automatizada, mudando o status para Unhealthy em caso de travamentos.

3. Alertas via Código (IaC)

Foi configurado um alerta simples de "Target Down" para monitorar a disponibilidade do simulador. A decisão de criar este alerta diretamente em código (`alerts.yml` no Prometheus) em vez da interface gráfica do Grafana foi tomada para garantir que o alerta seja versionado, seguro e facilmente reproduzível caso o container seja recriado.


## Dificuldades Encontradas e Soluções

Durante a construção do painel de *Latência (Percentil 95)* no Grafana, a consulta PromQL inicial não retornava dados ao utilizar a convenção padrão de `seconds`.

**Solução:** Ao analisar as métricas cruas expostas pela aplicação no `/metrics`, identifiquei que o simulador exportava o tempo de resposta nativamente em milissegundos (`http_request_duration_milliseconds_bucket`). Adaptei a query PromQL para buscar o nome exato da métrica e ajustei a unidade de medida padrão (Unit) do Grafana para *milliseconds*, garantindo a fidelidade e leitura correta do gráfico.

---

## Dashboard de Observabilidade

O dashboard foi construído no Grafana importando os dados do Prometheus e exibe as principais métricas de saúde da aplicação: Taxa de Requisições, Distribuição de Códigos HTTP (Status Codes) e Latência.

![Dashboard de Métricas do Simulador](./dashboardGRAFANA.png)

