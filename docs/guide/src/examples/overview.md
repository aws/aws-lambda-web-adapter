# Examples Overview

The repository includes working examples for many popular web frameworks, packaged as both Docker images and Zip packages.

## Python

New to FastAPI on Lambda? Start with the [FastAPI on AWS Lambda](./fastapi.md) guide.

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [FastAPI](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi) | Docker | No |
| [FastAPI in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-zip) | Zip | No |
| [FastAPI SnapStart](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-snapstart) | Docker | No |
| [FastAPI SnapStart Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-snapstart-zip) | Zip | No |
| [FastAPI Background Tasks](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-background-tasks) | Docker | No |
| [FastAPI Response Streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming) | Docker | Yes |
| [FastAPI Response Streaming Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming-zip) | Zip | Yes |
| [FastAPI Streaming on LMI](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming-lmi) | Docker | Yes |
| [FastAPI Backend Streaming (IAM Auth)](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-backend-only-response-streaming) | Docker | Yes |
| [Flask](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/flask) | Docker | No |
| [Flask in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/flask-zip) | Zip | No |
| [FastHTML](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fasthtml) | Docker | No |
| [FastHTML in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fasthtml-zip) | Zip | No |
| [FastHTML Response Streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fasthtml-response-streaming) | Docker | Yes |
| [FastHTML Response Streaming Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fasthtml-response-streaming-zip) | Zip | Yes |
| [Bedrock Agent FastAPI](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bedrock-agent-fastapi) | Docker | No |
| [Bedrock Agent FastAPI Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bedrock-agent-fastapi-zip) | Zip | No |

## JavaScript / TypeScript

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [Express.js](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/expressjs) | Docker | No |
| [Express.js in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/expressjs-zip) | Zip | No |
| [Express.js in Zip with OpenTelemetry](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/expressjs-otel-zip) | Zip | No |
| [Next.js](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/nextjs) | Docker | No |
| [Next.js in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/nextjs-zip) | Zip | No |
| [Next.js Response Streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/nextjs-response-streaming) | Docker | Yes |
| [SQS Express.js](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/sqs-expressjs) | Docker | No |
| [Remix](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/remix) | Docker | No |
| [Remix in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/remix-zip) | Zip | No |
| [SvelteKit SSR Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/sveltekit-ssr-zip) | Zip | No |
| [Hono in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/hono-zip) | Zip | No |
| [Bun GraphQL](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bun-graphql-zip) | Zip | No |
| [Bun GraphQL Streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bun-graphql-streaming-zip) | Zip | Yes |
| [Bun Hono](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bun-hono) | Docker | No |

## Java

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [SpringBoot](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/springboot) | Docker | No |
| [SpringBoot in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/springboot-zip) | Zip | No |
| [SpringBoot Response Streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/springboot-response-streaming-zip) | Zip | Yes |
| [Javalin in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/javalin-zip) | Zip | No |

## .NET

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [ASP.NET MVC](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/aspnet-mvc) | Docker | No |
| [ASP.NET MVC in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/aspnet-mvc-zip) | Zip | No |
| [ASP.NET Web API Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/aspnet-webapi-zip) | Zip | No |

## Rust

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [Actix Web in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/rust-actix-web-zip) | Zip | No |
| [Axum in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/rust-axum-zip) | Zip | No |

## Go

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [Gin](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/gin) | Docker | No |
| [Gin in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/gin-zip) | Zip | No |
| [Go HTTP Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/go-http-zip) | Zip | No |

## Other Languages

| Example | Packaging | Streaming |
|---------|-----------|-----------|
| [Nginx](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/nginx) | Docker | No |
| [Nginx in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/nginx-zip) | Zip | No |
| [Deno Oak in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/deno-zip) | Zip | No |
| [Ruby Sinatra](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/sinatra) | Docker | No |

## Observability

| Example | Packaging |
|---------|-----------|
| [Datadog](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/datadog) | Docker |
| [Datadog in Zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/datadog-zip) | Zip |

## Community Examples

- [Serverless Django](https://github.com/aws-hebrew-book/serverless-django) by [@efi-mk](https://github.com/efi-mk)
- [Laravel on Lambda](https://github.com/aws-samples/lambda-laravel)
