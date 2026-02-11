# Loja Veloz – Plataforma de Pedidos em Microsserviços

Projeto acadêmico demonstrando modernização de uma aplicação distribuída
com práticas de DevOps, Docker, Kubernetes, CI/CD e Infraestrutura como Código.

## Arquitetura

Serviços:
- API Gateway
- Pedidos
- Pagamentos
- Estoque
- PostgreSQL

Arquitetura baseada em microserviços com conteinerização e orquestração Kubernetes.

## Execução Local

Requisitos:
- Docker Desktop

Comando:

docker compose up -d

## Kubernetes

Estrutura organizada contendo:
- Deployment
- Service
- ConfigMap
- Secret

Deploy exemplo:

kubectl apply -f k8s/

## CI/CD

Pipeline automatiza build das imagens via GitHub Actions.

## Infraestrutura como Código

Terraform define namespace Kubernetes para ambiente de produção.

## Observabilidade (Conceitual)

Proposta inclui:
- Prometheus
- Grafana
- Jaeger + OpenTelemetry


