# Payment Service App – Microservicio de Pagos y Suscripciones

Microservicio completo de gestión de pagos, planes de suscripción y facturación recurrente con Stripe. Incluye Webhooks seguros, colas de mensajes con AWS SQS para procesamiento asíncrono y un dashboard administrativo en Next.js para visualizar transacciones en tiempo real.

## Objetivo

Simular un sistema de pagos de producción real para poder decir con propiedad:
- "Integré Stripe con suscripciones, webhooks verificados y reintentos automáticos"
- "Procesé pagos de forma asíncrona con AWS SQS y workers Lambda"
- "Construí un dashboard de transacciones en Next.js con datos en tiempo real"
- "Implementé arquitectura limpia con NestJS y documentación OpenAPI completa"

No es un producto para usuarios — es práctica de backend real con resultado demostrable en entrevistas.

## Por qué importa para el empleo

- **AWS SQS** y **AWS Lambda** son GAP REAL explícito (reclamo que los conozco, pero no los dominé)
- Falabella HUB Digital pedía "payment processing" como deseable y USS aceptó SQS como fortaleza
- Cierra la brecha entre conocer conceptualmente AWS y tener práctica demostrable

## Stack

| capa | tecnología |
|---|---|
| Backend | NestJS + TypeScript + Fastify |
| Pagos | Stripe API (pagos únicos + suscripciones + facturación recurrente) |
| Webhooks | Stripe Webhooks con firma verificada + reintentos automáticos |
| Cola asíncrona | AWS SQS + Workers (Lambda o NestJS consumer) |
| DB | PostgreSQL + Prisma ORM |
| Notificaciones | AWS SES (emails de confirmación/factura) |
| Dashboard | Next.js + React + TanStack Query |
| Docs | OpenAPI/Swagger |
| Auth | JWT |
| Infra | Docker + Docker Compose + GitHub Actions CI/CD |

## Features por fase

### Fase 1 — Core Stripe
- Integración Stripe: pagos únicos, suscripciones, facturación automática
- Webhook endpoint con verificación de firma (`stripe.webhooks.constructEvent`)
- Manejo de eventos: `payment_intent.succeeded`, `invoice.payment_failed`, `customer.subscription.deleted`
- Modelos Prisma: `Customer`, `Plan`, `Subscription`, `Payment`, `Invoice`

### Fase 2 — Procesamiento asíncrono (AWS SQS)
- Publicar eventos de pago a cola SQS después de cada webhook verificado
- Consumer worker que procesa la cola: actualiza estado en DB, envía emails vía SES
- Dead Letter Queue (DLQ) para mensajes fallidos
- Reintentos con backoff exponencial

### Fase 3 — Dashboard Next.js
- Listado de pagos con filtros (estado, plan, fecha)
- Detalle de suscripción por cliente
- Gráfico de MRR (Monthly Recurring Revenue)
- Estado de la cola SQS en tiempo real (mensajes pendientes/fallidos)

### Fase 4 — Facturación PDF
- Generación automática de facturas PDF en Lambda/worker
- Storage en S3
- Link de descarga en dashboard + email al cliente

## Arquitectura

```
[Stripe] → webhook → [NestJS API] → SQS queue
                                        ↓
                              [Worker / Lambda]
                              ├── actualiza DB (Prisma/PostgreSQL)
                              ├── envía email (SES)
                              └── genera factura PDF → S3

[Next.js Dashboard] ← REST API ← [NestJS API] ← PostgreSQL
```

## Alineación con NORTE

- AWS SQS → GAP REAL (señal directa de entrevistas)
- AWS Lambda → NORTE ×2
- AWS SES → wishlist de JL LTDA (quiso usar y no pudo)
- Jest + Supertest → NORTE ×2 (cubrir con tests en cada fase)

## Estado

Idea documentada. Sin repo, sin código. Empezar por Fase 1 (Stripe core) antes de SQS.
