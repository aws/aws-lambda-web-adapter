# FastAPI on AWS Lambda

This guide runs a FastAPI app on AWS Lambda with Lambda Web Adapter. Your app stays a normal FastAPI app run by uvicorn. The adapter turns Lambda events into HTTP requests to it, so you can still run and test it locally the usual way.

It covers:

- picking a zip package with a layer or a container image
- deploying with AWS SAM or the AWS CDK
- scale to zero and cold starts
- streaming responses over a Lambda function URL
- what to do about a local SQLite file

Where this repo has a working example, the section links it.

The snippets use `python3.15` and `AWS_IAM` function URLs. Some linked examples pin older Python runtimes or use `AuthType: NONE`. Any supported Python runtime works, and [Who can call the function URL](#who-can-call-the-function-url) explains the auth choice.

> **Lambda Web Functions.** Lambda now has two kinds of functions. Lambda Event Functions (previously called Lambda functions) are what this guide uses. [Lambda Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html) run a web app directly, with no adapter, and [load a FastAPI app](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-python.html) from `main:app`. As of this writing, Python on Web Functions is in public preview on the `python3.15` runtime ([Web Function runtimes](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-runtimes.html)). Preview runtimes aren't covered by the Lambda SLA or Technical Support, and aren't meant for production. For production apps, and for any app packaged as a container image, use Lambda Web Adapter on Event Functions as this guide shows.

## Zip or container

| | Zip package + layer | Container image |
|---|---|---|
| How the adapter gets in | Lambda layer, plus `AWS_LAMBDA_EXEC_WRAPPER=/opt/bootstrap` | One `COPY` line in your Dockerfile |
| Your start command | A `run.sh` handler that starts uvicorn | The image `CMD` |
| Runtime | AWS managed Python runtime (for example `python3.15`) | Any base image, such as `python:3.15-slim` |
| Good for | Small apps, fast builds, no registry | Native dependencies, large packages, the same image on Lambda, ECS or EC2 |
| Examples | [fastapi-zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-zip) | [fastapi](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi) |

Both run the same app code.

## The app

A minimal `app/main.py`:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "hello from Lambda"}
```

The adapter checks that the app is ready by sending `GET /` to it until it answers. Any status from 100 to 499 counts as ready. If your app has no `/` route, or `/` is slow, point the check at a health route with `AWS_LWA_READINESS_CHECK_PATH`. See [Readiness Check](../configuration/readiness-check.md).

## Deploy a zip package with SAM

The layer adds the adapter. `AWS_LAMBDA_EXEC_WRAPPER` tells Lambda to start it, and the handler `run.sh` starts uvicorn.

`app/run.sh`:

```bash
#!/bin/bash

PATH=$PATH:$LAMBDA_TASK_ROOT/bin \
    PYTHONPATH=$PYTHONPATH:/opt/python:$LAMBDA_RUNTIME_DIR \
    exec python -m uvicorn --port=$PORT main:app
```

`run.sh` must be executable (`chmod 755 app/run.sh`) and use LF line endings. See [Zip Packages](../getting-started/zip-packages.md) if you build on Windows.

`template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  FastAPIFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: app/
      Handler: run.sh
      Runtime: python3.15
      MemorySize: 256
      Timeout: 10
      Environment:
        Variables:
          AWS_LAMBDA_EXEC_WRAPPER: /opt/bootstrap
          PORT: 8000
      Layers:
        - !Sub arn:aws:lambda:${AWS::Region}:753240598075:layer:LambdaAdapterLayerX86:30
      Events:
        ApiEvent:
          Type: HttpApi

Outputs:
  FastAPIApi:
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.${AWS::URLSuffix}/"
```

`sam build` installs `app/requirements.txt` into the package. Then deploy:

```shell
sam build
sam deploy --guided
```

This template's HTTP API has no auth, so anyone with the URL can call it. That's fine for a quick test. For anything else, add auth on the API, such as an IAM or JWT authorizer, or check callers in your app.

For arm64, set `Architectures: [arm64]` and use the `LambdaAdapterLayerArm64` layer. The layer ARNs for every Region are in [Zip Packages](../getting-started/zip-packages.md).

## Deploy a container image with SAM

`app/Dockerfile`:

```dockerfile
FROM public.ecr.aws/docker/library/python:3.15-slim
COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:1.1.0 /lambda-adapter /opt/extensions/lambda-adapter
ENV PORT=8000
WORKDIR /var/task
COPY requirements.txt ./
RUN python -m pip install -r requirements.txt
COPY *.py ./
CMD exec uvicorn --port=$PORT main:app
```

The second line is the only Lambda-specific part. The same image runs on ECS, EKS or EC2, where the adapter does nothing.

`template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  FastAPIFunction:
    Type: AWS::Serverless::Function
    Properties:
      PackageType: Image
      MemorySize: 256
      Timeout: 10
      Events:
        ApiEvent:
          Type: HttpApi
    Metadata:
      Dockerfile: Dockerfile
      DockerContext: ./app
      DockerTag: v1
```

```shell
sam build
sam deploy --guided
```

Like the zip template, this HTTP API has no auth. See the note in the zip section above.

## Deploy with the CDK

The CDK app below, in TypeScript, deploys the same zip package. It bundles `requirements.txt` with the Lambda Python build image, attaches the adapter layer and adds a function URL. It needs `aws-cdk-lib` 2.276.0 or later for `Runtime.PYTHON_3_15`, and it assumes a CommonJS project, as `cdk init app --language typescript` creates.

```typescript
import * as path from 'path';
import { App, CfnOutput, Duration, Stack } from 'aws-cdk-lib';
import * as lambda from 'aws-cdk-lib/aws-lambda';

const app = new App();
const stack = new Stack(app, 'FastApiOnLambda');

const adapterLayer = lambda.LayerVersion.fromLayerVersionArn(
  stack,
  'LambdaWebAdapter',
  `arn:aws:lambda:${stack.region}:753240598075:layer:LambdaAdapterLayerX86:30`,
);

const fn = new lambda.Function(stack, 'FastAPIFunction', {
  runtime: lambda.Runtime.PYTHON_3_15,
  architecture: lambda.Architecture.X86_64,
  handler: 'run.sh',
  code: lambda.Code.fromAsset(path.join(__dirname, 'app'), {
    bundling: {
      image: lambda.Runtime.PYTHON_3_15.bundlingImage,
      command: [
        'bash', '-c',
        'pip install -r requirements.txt -t /asset-output && cp -au . /asset-output',
      ],
    },
  }),
  layers: [adapterLayer],
  memorySize: 256,
  timeout: Duration.seconds(10),
  environment: {
    AWS_LAMBDA_EXEC_WRAPPER: '/opt/bootstrap',
    PORT: '8000',
  },
});

const url = fn.addFunctionUrl({
  authType: lambda.FunctionUrlAuthType.AWS_IAM,
});

new CfnOutput(stack, 'FunctionUrl', { value: url.url });
```

The layer ARN uses `stack.region`, so the same app deploys to any Region the layer is published in.

For a container image, swap the function for:

```typescript
const fn = new lambda.DockerImageFunction(stack, 'FastAPIFunction', {
  code: lambda.DockerImageCode.fromImageAsset(path.join(__dirname, 'app')),
  memorySize: 256,
  timeout: Duration.seconds(10),
});
```

The Dockerfile already holds the adapter, so no layer or exec wrapper is needed.

### Who can call the function URL

`AWS_IAM` means only signed requests from allowed IAM principals get in. A caller needs both `lambda:InvokeFunctionUrl` and `lambda:InvokeFunction` permissions. See [Control access to Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html). `NONE` makes the URL public to anyone on the internet, and you pay for every call it gets. Use `NONE` only for public endpoints you mean to expose, and add your own auth inside the app if you do.

To call an `AWS_IAM` URL from your shell:

```shell
curl --aws-sigv4 "aws:amz:us-east-1:lambda" \
  --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
  -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
  "https://<url-id>.lambda-url.us-east-1.on.aws/"
```

Replace `us-east-1` with your function's Region in both places. `--aws-sigv4` needs curl 7.75 or later. The `x-amz-security-token` header is only needed with temporary credentials.

## Scale to zero and cold starts

Lambda runs your app only while requests come in. When it's idle, no execution environment runs, and you pay nothing for compute. The first request after that starts a new environment. Lambda starts the adapter and uvicorn, the adapter waits for the readiness check to pass, and then the request goes through. That startup is the cold start.

Ways to cut it down:

- Keep imports and startup work small. Heavy imports at module level run on every cold start.
- Give the function more memory. Lambda gives CPU in proportion to memory, so startup gets faster. At 1,769 MB, a function gets the equivalent of one vCPU.
- Use SnapStart. Lambda starts your app once, takes a snapshot, and restores new environments from it. It works with Python 3.12 and later, for zip and container images. For Python, you pay to cache each snapshot and each time an environment is restored from it. SnapStart doesn't work with provisioned concurrency, Amazon EFS, or `/tmp` larger than 512 MB. See [SnapStart](../features/snapstart.md), the [Lambda SnapStart docs](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html) and the [fastapi-snapstart-zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-snapstart-zip) example.
- If startup takes longer than Lambda's init phase allows, see [Async Initialization](../configuration/async-init.md).

## Stream responses over a function URL

By default Lambda buffers the whole response and sends it at the end. To send bytes as your app makes them, for server-sent events or slow LLM output, you need three things:

1. A FastAPI `StreamingResponse`.
2. `AWS_LWA_INVOKE_MODE=response_stream` on the function.
3. A function URL with invoke mode `RESPONSE_STREAM`.

`app/main.py`:

```python
import asyncio

from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


async def streamer():
    for word in "This is streaming from Lambda".split():
        yield word + "\n"
        await asyncio.sleep(0.5)


@app.get("/")
async def index():
    return StreamingResponse(streamer(), media_type="text/plain")
```

In SAM, add the variable and the function URL:

```yaml
      Timeout: 60
      Environment:
        Variables:
          AWS_LAMBDA_EXEC_WRAPPER: /opt/bootstrap
          AWS_LWA_INVOKE_MODE: response_stream
          PORT: 8000
      FunctionUrlConfig:
        AuthType: AWS_IAM
        InvokeMode: RESPONSE_STREAM
```

In the CDK, set the same variable in `environment` and the invoke mode on the URL:

```typescript
const url = fn.addFunctionUrl({
  authType: lambda.FunctionUrlAuthType.AWS_IAM,
  invokeMode: lambda.InvokeMode.RESPONSE_STREAM,
});
```

The two settings must match. Compression (`AWS_LWA_ENABLE_COMPRESSION`) doesn't work with streaming. API Gateway can also stream, but ALB can't. See [Response Streaming](../configuration/response-streaming.md).

Raise `Timeout` to cover your longest stream. For size, bandwidth, billing and VPC limits, see [Response streaming for Lambda Event Functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-response-streaming.html) in the Lambda docs.

Examples: [fastapi-response-streaming-zip](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming-zip) and [fastapi-response-streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming).

## What about a local SQLite file

Many FastAPI tutorials store data in a local SQLite file, such as `sqlite:///./app.db`. On Lambda, that doesn't work the way it does on your laptop:

- Your package (`/var/task`) is read-only, so SQLite can't write a database file there.
- `/tmp` is writable, but [each execution environment has its own `/tmp`](https://docs.aws.amazon.com/lambda/latest/dg/configuration-ephemeral-storage.html). It's 512 MB by default, up to 10,240 MB.
- Lambda [runs one environment per concurrent request](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html). Two environments mean two separate copies of the database, and their writes never meet.
- Lambda shuts environments down when it wants, and their `/tmp` goes with them. So anything written there can disappear.

So pick by what the database is for:

| The SQLite file holds | Do this |
|---|---|
| Read-only data you ship with the app | Bundle it in the package and open it read-only. With SQLAlchemy, that's `sqlite:///file:/var/task/data.db?mode=ro&uri=true`. |
| A cache you can rebuild | Copy or build it in `/tmp` at startup. Expect it to be lost. |
| Data you must keep | Move it to a managed database, such as Amazon DynamoDB or Amazon Aurora. As of this writing, Aurora serverless can [scale to zero ACUs and pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) when idle. |

Avoid putting a SQLite file you write to on a network file system such as Amazon EFS, shared across environments. SQLite [warns against](https://www.sqlite.org/useovernet.html) using it over a network file system, because file locking there can't be trusted.

## Run it locally

The app is plain FastAPI, so run it the usual way:

```shell
cd app
pip install -r requirements.txt
uvicorn main:app --port 8000
```

To run the Lambda version on your machine, use `sam local start-api` for the HTTP API templates. See [Local Debugging](../development/local-debugging.md).

## More FastAPI examples

| Example | What it adds |
|---|---|
| [fastapi-background-tasks](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-background-tasks) | Running work after the response is sent |
| [fastapi-snapstart](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-snapstart) | SnapStart with a container image |
| [fastapi-response-streaming-lmi](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-response-streaming-lmi) | Streaming on Lambda Managed Instances |
| [fastapi-backend-only-response-streaming](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/fastapi-backend-only-response-streaming) | Streaming behind IAM auth |
| [bedrock-agent-fastapi](https://github.com/aws/aws-lambda-web-adapter/tree/main/examples/bedrock-agent-fastapi) | A FastAPI app as an Amazon Bedrock agent action group |
