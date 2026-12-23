# FIAP Pós Tech · Software Architecture — Hackathon

Organização usada para a entrega do **Hackathon** da pós-graduação em Software Architecture (FIAP, 15SOAT): o **FIAP X**, um sistema em que o usuário faz login, envia vários vídeos de uma vez e baixa um `.zip` com um frame por segundo de cada um. O processamento roda em workers que escalam pela fila, e o usuário recebe e-mail se algo der errado.

## Grupo: Integradores

| Nome Completo | RM |
| --- | --- |
| Lucas Gardini Dias | 372237 |
| Thiago Aio | 372238 |

## Serviços

| Repositório | Descrição |
| --- | --- |
| [`hck-fiapx-auth-service`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-auth-service) | Cadastro, login e emissão de JWT (RS256/JWKS) — PostgreSQL |
| [`hck-fiapx-video-service`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-video-service) | API de vídeos: upload pré-assinado, status e download do zip — PostgreSQL e Redis |
| [`hck-fiapx-processor`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-processor) | Worker que extrai os frames com ffmpeg e gera o zip — SQS e S3 |
| [`hck-fiapx-notification-service`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-notification-service) | Notificação por e-mail do resultado do processamento — DynamoDB |

## Interface

| Repositório | Descrição |
| --- | --- |
| [`hck-fiapx-web`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-web) | Página web do FIAP X (Nuxt) |

## Plataforma

| Repositório | Descrição |
| --- | --- |
| [`hck-fiapx-infra-k8s`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-infra-k8s) | VPC, EKS, ECR, S3, SNS/SQS, API Gateway e add-ons do cluster — Terraform |
| [`hck-fiapx-infra-db`](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-infra-db) | RDS PostgreSQL, Redis e DynamoDB — Terraform |

## Como rodar

O [guia de execução](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-infra-db/blob/main/docs/guia-de-execucao.md) mostra o passo a passo do zero: clonar os repositórios lado a lado, subir o sistema inteiro na própria máquina (Docker, sem AWS) e subir numa conta do AWS Academy.

## Arquitetura

A [visão geral da arquitetura](https://github.com/FIAP-POS-TECH-SOFTWARE-ARCHITECTURE-HCK/hck-fiapx-video-service/blob/main/docs/arquitetura/visao-geral.md) descreve os serviços, a mensageria, a borda e o escalonamento; o índice completo (ADRs e diagramas) está em `docs/arquitetura/` do `hck-fiapx-video-service`.
