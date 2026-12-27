<div align="center">

# Iury Gregory

**Engenheiro de software · Backend, sistemas distribuídos e cloud**

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-0969DA?style=flat-square)](https://www.iurygregory.com.br)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/iury-gregory-com-br)
[![WakaTime](https://wakatime.com/badge/user/3553c5ac-7555-45b7-846e-1a984e01f36b.svg?style=flat-square)](https://wakatime.com/@iurygregory)

</div>

Desenvolvo APIs com **Kotlin, Java e Spring Boot**. Também cuido da operação de microsserviços na **AWS** com **Kubernetes**. Gosto de investigar falhas que, para quem está do outro lado da tela, parecem só uma demora na resposta.

<p>
  <a href="https://kotlinlang.org/" title="Kotlin"><img src="https://skillicons.dev/icons?i=kotlin" width="40" height="40" alt="Kotlin" /></a>
  <a href="https://www.java.com/" title="Java"><img src="https://skillicons.dev/icons?i=java" width="40" height="40" alt="Java" /></a>
  <a href="https://spring.io/" title="Spring"><img src="https://skillicons.dev/icons?i=spring" width="40" height="40" alt="Spring" /></a>
  <a href="https://aws.amazon.com/" title="AWS"><img src="https://skillicons.dev/icons?i=aws" width="40" height="40" alt="AWS" /></a>
  <a href="https://kubernetes.io/" title="Kubernetes"><img src="https://skillicons.dev/icons?i=kubernetes" width="40" height="40" alt="Kubernetes" /></a>
</p>

## Um café, duas requisições

Imagine que você pediu um expresso pelo celular. O barista já começou a preparar o café, mas a conexão caiu antes de a confirmação chegar à sua tela.

**Como a API distingue “Tentar de novo” de “Pedir outro igual”?**

Os itens e o preço são idênticos. Eu faria o aplicativo gerar uma **chave de idempotência** por pedido. Digamos que a chave do primeiro pedido seja `abc`.

| Ação | Chave | Resultado |
| --- | --- | --- |
| Tentar de novo | `abc` | A API recupera o pedido original. |
| Pedir outro igual | `xyz` | A API cria um segundo pedido. |

<details>
<summary><strong>E se a API cair entre salvar o pedido e avisar o barista?</strong></summary>

Eu gravaria o pedido e um evento pendente na mesma transação. Com esse padrão, chamado **Transactional Outbox**, um processo separado pode publicar o evento mesmo que a API pare logo após a gravação.

```mermaid
flowchart TD
    A["Celular"] -->|"Pedido com chave"| B["API"]
    B -->|"Uma transação"| C[("Pedido + evento pendente")]
    C --> D["Publicador"]
    D --> E["Fila"]
    E --> F["Painel do barista"]
```

Se o evento chegar duas vezes, uma restrição de unicidade pelo identificador do pedido evita duplicar a comanda no painel.

Como o aviso pode ficar na fila, eu mostraria “Pedido recebido” assim que a API confirmasse a gravação. O status “Em preparo” viria quando o barista começasse a fazer o café.

*Este diagrama ilustra uma cafeteria fictícia.*

</details>

## Do contrato à produção

- **Contrato.** Se o aplicativo reutilizasse a chave `abc` para pedir um cappuccino, eu responderia com `409 Conflict` e manteria o expresso.
- **Concorrência.** Eu enviaria duas requisições simultâneas com a mesma chave e verificaria se o banco registrou um único pedido para aquele cliente.
- **Observabilidade.** Uma API rápida pode esconder uma fila parada. Eu mediria a idade do pedido mais antigo que ainda não apareceu no painel.

O **frontend** complementa meu trabalho em backend. Desenvolvi meu portfólio em português e inglês com **Next.js, React e TypeScript**.

## Tecnologias por área

<details>
<summary><strong>Backend e dados</strong> · Kotlin, Java, TypeScript, PostgreSQL e Redis</summary>

<p>
  <a href="https://www.typescriptlang.org/" title="TypeScript"><img src="https://skillicons.dev/icons?i=ts" width="40" height="40" alt="TypeScript" /></a>
  <a href="https://nodejs.org/" title="Node.js"><img src="https://skillicons.dev/icons?i=nodejs" width="40" height="40" alt="Node.js" /></a>
  <a href="https://nestjs.com/" title="NestJS"><img src="https://skillicons.dev/icons?i=nestjs" width="40" height="40" alt="NestJS" /></a>
  <a href="https://graphql.org/" title="GraphQL"><img src="https://skillicons.dev/icons?i=graphql" width="40" height="40" alt="GraphQL" /></a>
  <a href="https://www.postgresql.org/" title="PostgreSQL"><img src="https://skillicons.dev/icons?i=postgres" width="40" height="40" alt="PostgreSQL" /></a>
  <a href="https://redis.io/" title="Redis"><img src="https://skillicons.dev/icons?i=redis" width="40" height="40" alt="Redis" /></a>
  <a href="https://www.prisma.io/" title="Prisma"><img src="https://skillicons.dev/icons?i=prisma" width="40" height="40" alt="Prisma" /></a>
  <a href="https://www.mysql.com/" title="MySQL"><img src="https://skillicons.dev/icons?i=mysql" width="40" height="40" alt="MySQL" /></a>
  <a href="https://www.mongodb.com/" title="MongoDB"><img src="https://skillicons.dev/icons?i=mongodb" width="40" height="40" alt="MongoDB" /></a>
</p>

- **Serviços** com Spring Boot na JVM e com NestJS, Fastify ou Express em Node.js.
- **Contratos de API** com OpenAPI para REST e geração de tipos com GraphQL Codegen para GraphQL.
- **Modelagem e persistência** com PostgreSQL, MySQL, MongoDB e Prisma. Para cache, uso Redis.
- **Arquitetura** orientada a domínios. Uso princípios de Clean Architecture e o padrão Repository para separar regras de negócio e persistência.

</details>

<details>
<summary><strong>Mensageria e tempo real</strong> · Kafka, RabbitMQ, Amazon SQS e SNS</summary>

<p>
  <a href="https://kafka.apache.org/" title="Apache Kafka"><img src="https://skillicons.dev/icons?i=kafka" width="40" height="40" alt="Apache Kafka" /></a>
  <a href="https://www.rabbitmq.com/" title="RabbitMQ"><img src="https://skillicons.dev/icons?i=rabbitmq" width="40" height="40" alt="RabbitMQ" /></a>
</p>

Uso filas e eventos para integrar serviços. Para atualizar interfaces em tempo real, trabalho com WebSockets e Socket.IO.

</details>

<details>
<summary><strong>Cloud, entrega e observabilidade</strong> · AWS, Kubernetes e Datadog</summary>

<p>
  <a href="https://cloud.google.com/" title="Google Cloud"><img src="https://skillicons.dev/icons?i=gcp" width="40" height="40" alt="Google Cloud" /></a>
  <a href="https://www.docker.com/" title="Docker"><img src="https://skillicons.dev/icons?i=docker" width="40" height="40" alt="Docker" /></a>
  <a href="https://www.kernel.org/" title="Linux"><img src="https://skillicons.dev/icons?i=linux" width="40" height="40" alt="Linux" /></a>
  <a href="https://www.jenkins.io/" title="Jenkins"><img src="https://skillicons.dev/icons?i=jenkins" width="40" height="40" alt="Jenkins" /></a>
  <a href="https://github.com/features/actions" title="GitHub Actions"><img src="https://skillicons.dev/icons?i=githubactions" width="40" height="40" alt="GitHub Actions" /></a>
</p>

- **Infraestrutura** na AWS e no Google Cloud, com Linux, Docker e Kubernetes.
- **CI/CD** com Jenkins, GitHub Actions, CircleCI e AWS CodePipeline.
- **Logs, métricas e traces** com Datadog, Grafana, Elastic Observability e OpenTelemetry.

</details>

<details>
<summary><strong>Testes e interfaces</strong> · JUnit, Playwright, React e Angular</summary>

<p>
  <a href="https://jestjs.io/" title="Jest"><img src="https://skillicons.dev/icons?i=jest" width="40" height="40" alt="Jest" /></a>
  <a href="https://vitest.dev/" title="Vitest"><img src="https://skillicons.dev/icons?i=vitest" width="40" height="40" alt="Vitest" /></a>
  <a href="https://playwright.dev/" title="Playwright"><img src="https://raw.githubusercontent.com/microsoft/playwright/main/packages/web/src/assets/playwright-logo.svg" width="40" height="40" alt="Playwright" /></a>
</p>

Escrevo testes unitários, de integração, de contrato e de ponta a ponta. Entre as ferramentas que uso estão JUnit, Jest, Vitest, Testing Library e Playwright.

<p>
  <a href="https://react.dev/" title="React"><img src="https://skillicons.dev/icons?i=react" width="40" height="40" alt="React" /></a>
  <a href="https://nextjs.org/" title="Next.js"><img src="https://skillicons.dev/icons?i=nextjs" width="40" height="40" alt="Next.js" /></a>
  <a href="https://angular.dev/" title="Angular"><img src="https://skillicons.dev/icons?i=angular" width="40" height="40" alt="Angular" /></a>
  <a href="https://vite.dev/" title="Vite"><img src="https://skillicons.dev/icons?i=vite" width="40" height="40" alt="Vite" /></a>
  <a href="https://mui.com/" title="Material UI"><img src="https://skillicons.dev/icons?i=materialui" width="40" height="40" alt="Material UI" /></a>
</p>

Também uso Angular, Vite e Material UI em projetos de frontend. Trabalho com acessibilidade e internacionalização. Integro APIs REST e uso Apollo Client para GraphQL.

</details>

<details>
<summary><strong>Outros projetos e estudos</strong> · Aplicações móveis, web e visão computacional</summary>

<p>
  <a href="https://www.python.org/" title="Python"><img src="https://skillicons.dev/icons?i=python" width="40" height="40" alt="Python" /></a>
  <a href="https://www.php.net/" title="PHP"><img src="https://skillicons.dev/icons?i=php" width="40" height="40" alt="PHP" /></a>
  <a href="https://laravel.com/" title="Laravel"><img src="https://skillicons.dev/icons?i=laravel" width="40" height="40" alt="Laravel" /></a>
  <a href="https://www.djangoproject.com/" title="Django"><img src="https://skillicons.dev/icons?i=django" width="40" height="40" alt="Django" /></a>
  <a href="https://flutter.dev/" title="Flutter"><img src="https://skillicons.dev/icons?i=flutter" width="40" height="40" alt="Flutter" /></a>
</p>

- **Aplicações móveis** com React Native, Expo, Flutter, Ionic e Android com Kotlin.
- **Desenvolvimento web** com Python, PHP, JavaScript, Laravel, Django REST Framework, .NET Core e Firebase.
- **Visão computacional** com foco em detecção e reconhecimento facial.

</details>
