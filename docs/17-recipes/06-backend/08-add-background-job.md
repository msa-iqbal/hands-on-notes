# Add Background Jobs

Background jobs allow an application to execute time-consuming or deferred tasks outside the normal HTTP request-response lifecycle.

Instead of making a user wait while an API sends emails, generates reports, processes uploaded files, or communicates with external services, the API can enqueue a job and return immediately. A separate worker processes the job asynchronously.

This recipe demonstrates how to implement background job processing in a NestJS application using **BullMQ**, **Redis**, and **NestJS BullMQ integration**.

# 🗁 What Are Background Jobs?

A background job is a unit of work that is scheduled for asynchronous execution.

Typical use cases include:

* Sending transactional emails and notifications.
* Processing uploaded images and documents.
* Generating PDF reports and exports.
* Importing and exporting large datasets.
* Synchronizing data with external services.
* Processing payment-related follow-up tasks.
* Running scheduled maintenance operations.
* Performing expensive calculations.

A typical HTTP request should enqueue the task rather than execute the entire operation synchronously.

# 🗁 Synchronous vs Asynchronous Processing

Synchronous processing:

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant EmailService

    Client->>API: POST /users
    API->>EmailService: Send welcome email
    EmailService-->>API: Email sent
    API-->>Client: 201 Created
```

The API waits for the email service to finish. If the email provider is slow or unavailable, the request may also become slow or fail.

Asynchronous processing:

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Redis
    participant Worker
    participant EmailService

    Client->>API: POST /users
    API->>Redis: Add email job
    Redis-->>API: Job accepted
    API-->>Client: 201 Created
    Worker->>Redis: Fetch pending job
    Redis-->>Worker: Job data
    Worker->>EmailService: Send welcome email
    EmailService-->>Worker: Email sent
    Worker->>Redis: Mark job completed
```

The API returns after the job is accepted into the queue. A worker processes it independently.

# 🗁 Understand the Main Components

A BullMQ-based background processing system contains several components:

| Component | Responsibility |
|---|---|
| Producer | Creates and submits jobs |
| Queue | Stores jobs waiting for processing |
| Redis | Provides queue storage and coordination |
| Worker | Retrieves and executes jobs |
| Processor | Contains the actual job logic |
| Scheduler | Triggers jobs at specified times or intervals |
| Queue Events | Reports job lifecycle events |

BullMQ uses Redis to coordinate job processing and maintain queue state.

# 🗁 Architecture

```mermaid
flowchart TD
    A[Client Request] --> B[NestJS API]
    B --> C[Job Producer]
    C --> D[BullMQ Queue]
    D <--> E[(Redis)]
    E --> F[BullMQ Worker]
    F --> G[Job Processor]
    G --> H[External Service or Database]
    F --> I[Job Result and Status]
    I --> E
```

The API and worker can run in the same NestJS application during development. In production, they can run as separate processes or independently deployed services.

# 🗁 Prerequisites

Install or prepare the following:

* Node.js supported by your NestJS version.
* NestJS application.
* Redis server.
* npm or another Node.js package manager.
* Basic knowledge of dependency injection and NestJS modules.

Check the installed versions:

```bash
node --version
npm --version
redis-server --version
```

Check Redis connectivity:

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

If Redis is not installed, use Docker for local development:

```bash
docker run -d \
  --name background-redis \
  -p 6379:6379 \
  redis:7-alpine
```

Verify the container:

```bash
docker ps
```

Test Redis:

```bash
docker exec background-redis redis-cli ping
```

# 🗁 Install Dependencies

Install NestJS BullMQ integration and BullMQ:

```bash
npm install @nestjs/bullmq bullmq
```

Install environment configuration and validation packages if they are not already installed:

```bash
npm install @nestjs/config joi
```

Install development dependencies if needed:

```bash
npm install -D @types/node
```

The main packages are:

| Package | Purpose |
|---|---|
| `@nestjs/bullmq` | Integrates BullMQ with NestJS |
| `bullmq` | Queue and worker implementation |
| `@nestjs/config` | Environment configuration |
| `joi` | Environment variable validation |

# 🗁 Configure Environment Variables

Create or update the `.env` file:

```env
NODE_ENV=development

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
```

For production, use a managed Redis service or a secured Redis deployment.

Never commit production credentials to version control.

Add `.env` to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create `.env.example`:

```env
NODE_ENV=development

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
```

# 🗁 Configure Redis Connection

Create the following configuration file:

`src/config/redis.config.ts`

```typescript
import { registerAs } from '@nestjs/config';

export default registerAs('redis', () => ({
  host: process.env.REDIS_HOST ?? '127.0.0.1',
  port: Number(process.env.REDIS_PORT ?? 6379),
  password: process.env.REDIS_PASSWORD || undefined,
  db: Number(process.env.REDIS_DB ?? 0),
}));
```

Register configuration in the application module:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { BullModule } from '@nestjs/bullmq';

import redisConfig from './config/redis.config';
import { EmailModule } from './email/email.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [redisConfig],
    }),

    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        connection: {
          host: config.getOrThrow<string>('redis.host'),
          port: config.getOrThrow<number>('redis.port'),
          password: config.get<string>('redis.password'),
          db: config.getOrThrow<number>('redis.db'),
        },
      }),
    }),

    EmailModule,
  ],
})
export class AppModule {}
```

`BullModule.forRootAsync()` configures the shared BullMQ connection using NestJS dependency injection.

# 🗁 Create the Background Job Module

Create a module for email-related background processing:

```bash
nest g module email
nest g service email
```

A practical project structure:

```text
src/
├── config/
│   └── redis.config.ts
├── email/
│   ├── dto/
│   │   └── send-email.dto.ts
│   ├── processors/
│   │   └── email.processor.ts
│   ├── email.controller.ts
│   ├── email.module.ts
│   ├── email.queue.ts
│   └── email.service.ts
├── app.module.ts
└── main.ts
```

The responsibilities are separated:

* Controller: Receives HTTP requests.
* Service: Adds jobs to the queue.
* Queue: Defines the queue name and job configuration.
* Processor: Executes the job.
* DTO: Validates incoming request data.

# 🗁 Define the Queue Name

Create:

`src/email/email.queue.ts`

```typescript
export const EMAIL_QUEUE = 'email-queue';

export const EMAIL_JOB = {
  SEND: 'send-email',
} as const;
```

Centralizing queue and job names prevents inconsistent string values across the application.

# 🗁 Define the Job Data DTO

Create:

`src/email/dto/send-email.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';

export class SendEmailDto {
  @IsEmail()
  to: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(200)
  subject: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(10000)
  body: string;

  @IsOptional()
  @IsString()
  @MaxLength(100)
  correlationId?: string;
}
```

The DTO describes the data required by the job.

The `correlationId` is optional and can help trace a job across application logs and external services.

If `class-validator` and `class-transformer` are not installed:

```bash
npm install class-validator class-transformer
```

Enable validation globally in `src/main.ts`:

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

# 🗁 Register the Queue

Update:

`src/email/email.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bullmq';

import { EMAIL_QUEUE } from './email.queue';
import { EmailController } from './email.controller';
import { EmailService } from './email.service';
import { EmailProcessor } from './processors/email.processor';

@Module({
  imports: [
    BullModule.registerQueue({
      name: EMAIL_QUEUE,
    }),
  ],
  controllers: [EmailController],
  providers: [EmailService, EmailProcessor],
  exports: [EmailService],
})
export class EmailModule {}
```

`BullModule.registerQueue()` registers the queue within the module.

# 🗁 Implement the Job Producer

A producer adds jobs to the queue.

Create:

`src/email/email.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';

import { EMAIL_JOB, EMAIL_QUEUE } from './email.queue';
import { SendEmailDto } from './dto/send-email.dto';

@Injectable()
export class EmailService {
  constructor(
    @InjectQueue(EMAIL_QUEUE)
    private readonly emailQueue: Queue,
  ) {}

  async enqueueEmail(dto: SendEmailDto) {
    const job = await this.emailQueue.add(
      EMAIL_JOB.SEND,
      {
        ...dto,
      },
      {
        attempts: 5,
        backoff: {
          type: 'exponential',
          delay: 2000,
        },
        removeOnComplete: {
          age: 24 * 60 * 60,
          count: 1000,
        },
        removeOnFail: {
          age: 7 * 24 * 60 * 60,
        },
      },
    );

    return {
      jobId: job.id,
      queue: EMAIL_QUEUE,
      status: 'queued',
    };
  }
}
```

Important options:

| Option | Description |
|---|---|
| `attempts` | Maximum processing attempts |
| `backoff` | Delay strategy between retries |
| `removeOnComplete` | Retention policy for completed jobs |
| `removeOnFail` | Retention policy for failed jobs |
| `jobId` | Optional custom job identifier |
| `delay` | Delays execution by a specified number of milliseconds |
| `priority` | Controls relative job priority |

The exponential backoff strategy increases the delay between retries.

For example, with a 2-second initial delay, retry intervals grow approximately as follows:

```text
Attempt 1: Immediate execution
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
Attempt 5: 16 seconds
```

Actual execution timing can also depend on worker availability and queue conditions.

# 🗁 Implement the Job Processor

Create:

`src/email/processors/email.processor.ts`

```typescript
import {
  Processor,
  WorkerHost,
  OnWorkerEvent,
} from '@nestjs/bullmq';

import { Job } from 'bullmq';

import { EMAIL_JOB, EMAIL_QUEUE } from '../email.queue';

interface SendEmailJobData {
  to: string;
  subject: string;
  body: string;
  correlationId?: string;
}

@Processor(EMAIL_QUEUE, {
  concurrency: 5,
})
export class EmailProcessor extends WorkerHost {
  async process(job: Job<SendEmailJobData>): Promise<void> {
    switch (job.name) {
      case EMAIL_JOB.SEND:
        await this.sendEmail(job);
        break;

      default:
        throw new Error(`Unsupported job type: ${job.name}`);
    }
  }

  private async sendEmail(
    job: Job<SendEmailJobData>,
  ): Promise<void> {
    const { to, subject, body, correlationId } = job.data;

    console.log('Processing email job:', {
      jobId: job.id,
      to,
      correlationId,
    });

    // Replace this with a real email provider integration.
    await this.simulateEmailDelivery(to, subject, body);

    console.log('Email job completed:', job.id);
  }

  private async simulateEmailDelivery(
    to: string,
    subject: string,
    body: string,
  ): Promise<void> {
    console.log({
      message: 'Email delivered successfully',
      to,
      subject,
      body,
    });
  }

  @OnWorkerEvent('completed')
  onCompleted(job: Job): void {
    console.log(`Job ${job.id} completed`);
  }

  @OnWorkerEvent('failed')
  onFailed(job: Job | undefined, error: Error): void {
    console.error(
      `Job ${job?.id ?? 'unknown'} failed:`,
      error.message,
    );
  }
}
```

`WorkerHost` provides the worker processing lifecycle.

The `process()` method receives a BullMQ job and executes the corresponding task.

The `concurrency` option allows a worker to process multiple jobs concurrently. Choose a value appropriate for the workload and available resources.

The example simulates email delivery. Replace it with a real provider integration before using it in production.

# 🗁 Expose an API Endpoint

Create:

`src/email/email.controller.ts`

```typescript
import {
  Body,
  Controller,
  HttpCode,
  HttpStatus,
  Post,
} from '@nestjs/common';

import { EmailService } from './email.service';
import { SendEmailDto } from './dto/send-email.dto';

@Controller('emails')
export class EmailController {
  constructor(
    private readonly emailService: EmailService,
  ) {}

  @Post()
  @HttpCode(HttpStatus.ACCEPTED)
  async sendEmail(@Body() dto: SendEmailDto) {
    return this.emailService.enqueueEmail(dto);
  }
}
```

The endpoint returns HTTP `202 Accepted` because the request has been accepted for asynchronous processing, not because the email has already been delivered.

# 🗁 Test the API

Start Redis:

```bash
docker start background-redis
```

Start the NestJS application:

```bash
npm run start:dev
```

Submit a job:

```bash
curl -X POST http://localhost:3000/emails \
  -H "Content-Type: application/json" \
  -d '{
    "to": "user@example.com",
    "subject": "Welcome",
    "body": "Welcome to our application!",
    "correlationId": "registration-1001"
  }'
```

Example response:

```json
{
  "jobId": "1",
  "queue": "email-queue",
  "status": "queued"
}
```

The exact job ID is generated by BullMQ and may differ.

Check the NestJS terminal. The worker should receive and process the job.

Example logs:

```text
Processing email job: {
  jobId: '1',
  to: 'user@example.com',
  correlationId: 'registration-1001'
}

{
  message: 'Email delivered successfully',
  to: 'user@example.com',
  subject: 'Welcome',
  body: 'Welcome to our application!'
}

Email job completed: 1
Job 1 completed
```

# 🗁 Add a Real Email Provider

A production worker should use an actual email delivery provider.

For example, install Nodemailer:

```bash
npm install nodemailer
npm install -D @types/nodemailer
```

Add provider configuration:

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-smtp-user
SMTP_PASSWORD=your-smtp-password
SMTP_FROM=noreply@example.com
```

Create:

`src/email/email.transport.ts`

```typescript
import {
  Injectable,
  OnModuleDestroy,
} from '@nestjs/common';

import { ConfigService } from '@nestjs/config';
import nodemailer, {
  Transporter,
} from 'nodemailer';

@Injectable()
export class EmailTransport implements OnModuleDestroy {
  private readonly transporter: Transporter;

  constructor(
    private readonly config: ConfigService,
  ) {
    this.transporter = nodemailer.createTransport({
      host: this.config.getOrThrow<string>('SMTP_HOST'),
      port: this.config.getOrThrow<number>('SMTP_PORT'),
      secure:
        this.config.get<number>('SMTP_PORT') === 465,
      auth: {
        user: this.config.getOrThrow<string>('SMTP_USER'),
        pass: this.config.getOrThrow<string>('SMTP_PASSWORD'),
      },
    });
  }

  async send(
    to: string,
    subject: string,
    body: string,
  ): Promise<void> {
    await this.transporter.sendMail({
      from: this.config.getOrThrow<string>('SMTP_FROM'),
      to,
      subject,
      text: body,
    });
  }

  async onModuleDestroy(): Promise<void> {
    this.transporter.close();
  }
}
```

Register `EmailTransport` as a provider in `EmailModule`:

```typescript
providers: [
  EmailService,
  EmailProcessor,
  EmailTransport,
],
```

Inject it into the processor and replace the simulation:

```typescript
import { EmailTransport } from '../email.transport';

@Processor(EMAIL_QUEUE, {
  concurrency: 5,
})
export class EmailProcessor extends WorkerHost {
  constructor(
    private readonly emailTransport: EmailTransport,
  ) {
    super();
  }

  async process(job: Job<SendEmailJobData>): Promise<void> {
    switch (job.name) {
      case EMAIL_JOB.SEND:
        await this.emailTransport.send(
          job.data.to,
          job.data.subject,
          job.data.body,
        );
        break;

      default:
        throw new Error(`Unsupported job type: ${job.name}`);
    }
  }
}
```

A production implementation should also validate email addresses, handle provider-specific errors, and avoid logging sensitive message contents.

# 🗁 Configure Retry and Failure Handling

External services can fail temporarily because of:

* Network interruptions.
* Rate limits.
* SMTP provider outages.
* Temporary service unavailability.
* Connection timeouts.

BullMQ supports automatic retries through the `attempts` and `backoff` options.

Example:

```typescript
await this.emailQueue.add(
  EMAIL_JOB.SEND,
  dto,
  {
    attempts: 5,
    backoff: {
      type: 'exponential',
      delay: 1000,
    },
  },
);
```

The job is retried when the processor throws an error.

A processor should not swallow errors that need to trigger retries.

Correct:

```typescript
async process(job: Job): Promise<void> {
  try {
    await this.performTask(job.data);
  } catch (error) {
    console.error('Job processing failed:', error);
    throw error;
  }
}
```

Incorrect:

```typescript
async process(job: Job): Promise<void> {
  try {
    await this.performTask(job.data);
  } catch (error) {
    console.error(error);

    // The worker may treat the job as successful.
  }
}
```

After all configured attempts fail, BullMQ marks the job as failed.

A failed job can be inspected, retried manually, or handled through an operational recovery process.

# 🗁 Use Job Priorities

Some tasks should be processed before others.

For example:

* Password reset emails may have higher priority.
* Bulk marketing emails may have lower priority.
* Internal maintenance tasks may use normal priority.

Add a job with a priority:

```typescript
await this.emailQueue.add(
  EMAIL_JOB.SEND,
  dto,
  {
    priority: 1,
  },
);
```

Add a lower-priority job:

```typescript
await this.emailQueue.add(
  EMAIL_JOB.SEND,
  dto,
  {
    priority: 10,
  },
);
```

In BullMQ, lower numeric priority values represent higher priority. Priority scheduling introduces additional processing overhead, so use it when ordering is important.

# 🗁 Schedule Delayed Jobs

BullMQ supports delayed jobs.

For example, schedule a reminder email to run after 10 minutes:

```typescript
await this.emailQueue.add(
  EMAIL_JOB.SEND,
  {
    to: 'user@example.com',
    subject: 'Reminder',
    body: 'This is your reminder.',
  },
  {
    delay: 10 * 60 * 1000,
  },
);
```

The job remains delayed until its scheduled execution time.

Delayed jobs are useful for:

* Email reminders.
* Subscription expiration notifications.
* Payment follow-ups.
* Deferred processing.
* Temporary account-related actions.

A delayed job is not guaranteed to execute at an exact millisecond. Actual execution depends on worker availability and queue scheduling.

# 🗁 Schedule Repeating Jobs

For recurring tasks, BullMQ supports repeatable jobs and Job Schedulers. The recommended scheduling API depends on the installed BullMQ version.

With BullMQ versions supporting Job Schedulers, a scheduler can be created using `upsertJobScheduler()`:

```typescript
await this.emailQueue.upsertJobScheduler(
  'daily-report',
  {
    pattern: '0 9 * * *',
  },
  {
    name: 'send-daily-report',
    data: {
      reportType: 'daily',
    },
    opts: {
      attempts: 3,
      backoff: {
        type: 'exponential',
        delay: 5000,
      },
    },
  },
);
```

The cron expression `0 9 * * *` represents 9:00 AM according to the scheduler's configured timezone behavior.

Define the timezone and daylight-saving expectations explicitly for business-critical schedules. Do not assume that a server's local timezone matches the application's business timezone.

# 🗁 Monitor Job Status

A queue can contain jobs in different states:

| State | Meaning |
|---|---|
| `waiting` | Waiting to be processed |
| `active` | Currently being processed |
| `completed` | Successfully processed |
| `failed` | Processing failed |
| `delayed` | Scheduled for later execution |
| `waiting-children` | Waiting for dependent child jobs |
| `paused` | Queue processing is paused |

You can retrieve queue counts through the injected queue instance:

```typescript
async getQueueCounts() {
  return this.emailQueue.getJobCounts(
    'waiting',
    'active',
    'completed',
    'failed',
    'delayed',
    'paused',
  );
}
```

Example result:

```json
{
  "waiting": 12,
  "active": 2,
  "completed": 150,
  "failed": 3,
  "delayed": 5,
  "paused": 0
}
```

These counts are illustrative. Actual values depend on the queue.

# 🗁 Add a Queue Monitoring Endpoint

For internal operational monitoring, expose queue statistics through a protected endpoint.

Example controller:

```typescript
import {
  Controller,
  Get,
} from '@nestjs/common';

import { EmailService } from './email.service';

@Controller('internal/queues')
export class EmailQueueController {
  constructor(
    private readonly emailService: EmailService,
  ) {}

  @Get('email')
  async getEmailQueueStatus() {
    return this.emailService.getQueueCounts();
  }
}
```

Register the controller in `EmailModule`:

```typescript
controllers: [
  EmailController,
  EmailQueueController,
],
```

Protect internal queue endpoints with authentication and authorization. Queue statistics can reveal operational information and should not be exposed publicly.

# 🗁 Retrieve a Job by ID

You can retrieve a job from the queue using its identifier:

```typescript
async getJob(jobId: string) {
  const job = await this.emailQueue.getJob(jobId);

  if (!job) {
    return null;
  }

  return {
    id: job.id,
    name: job.name,
    data: job.data,
    progress: job.progress,
    attemptsMade: job.attemptsMade,
    failedReason: job.failedReason,
    returnvalue: job.returnvalue,
    state: await job.getState(),
  };
}
```

Avoid returning sensitive job payloads directly to clients. Return only the fields required by the application's authorization and monitoring model.

# 🗁 Update Job Progress

Long-running jobs can report their progress.

Inside a processor:

```typescript
async process(job: Job): Promise<void> {
  await job.updateProgress(10);

  await this.prepareData();

  await job.updateProgress(40);

  await this.processRecords();

  await job.updateProgress(80);

  await this.finalizeTask();

  await job.updateProgress(100);
}
```

Retrieve progress:

```typescript
const job = await this.emailQueue.getJob(jobId);

if (!job) {
  return null;
}

return {
  id: job.id,
  progress: job.progress,
  state: await job.getState(),
};
```

Progress reporting is especially useful for report generation, imports, exports, and bulk processing.

# 🗁 Prevent Duplicate Jobs

Repeated API requests can accidentally enqueue the same task multiple times.

BullMQ supports custom job IDs:

```typescript
await this.emailQueue.add(
  EMAIL_JOB.SEND,
  dto,
  {
    jobId: `welcome-${userId}`,
  },
);
```

A custom job ID can prevent another job with the same identifier from being added while the existing job remains in the queue.

However, job ID deduplication is not a complete business-level idempotency strategy. Once a job is removed according to the retention policy, the same ID may be accepted again.

For important operations, use durable application-level idempotency records or unique database constraints.

# 🗁 Make Job Processing Idempotent

A job may execute more than once because of retries, worker interruptions, or recovery after failures.

An idempotent job produces the same intended business outcome when executed repeatedly.

For example, avoid charging a payment without checking whether the transaction has already been processed.

A simplified database-backed pattern:

```typescript
async processPayment(paymentId: string): Promise<void> {
  const payment = await this.paymentRepository.findOne({
    where: { id: paymentId },
  });

  if (!payment) {
    throw new Error('Payment not found');
  }

  if (payment.status === 'completed') {
    return;
  }

  await this.paymentProvider.capture(payment);

  await this.paymentRepository.update(
    paymentId,
    {
      status: 'completed',
    },
  );
}
```

This example illustrates the principle but is not sufficient for every payment workflow. Production payment processing should use provider idempotency keys, durable transaction state, and concurrency-safe database operations.

# 🗁 Separate API and Worker Processes

For development, the API and worker can run in one NestJS application.

For production, separating them provides independent scaling and deployment.

Example architecture:

```mermaid
flowchart TD
    A[Clients] --> B[API Instances]
    B --> C[(Redis Queue)]
    C --> D[Worker Instance 1]
    C --> E[Worker Instance 2]
    C --> F[Worker Instance 3]
    D --> G[Email Provider]
    E --> H[Report Service]
    F --> I[External API]
```

A separate worker application can import the same queue configuration and processor modules.

One possible project layout:

```text
apps/
├── api/
│   └── src/
│       ├── app.module.ts
│       └── main.ts
└── worker/
    └── src/
        ├── worker.module.ts
        └── main.ts

libs/
└── email/
    └── src/
        ├── email.module.ts
        ├── email.queue.ts
        ├── email.service.ts
        └── processors/
            └── email.processor.ts
```

The API application registers the queue producer. The worker application registers the processor and starts its worker process.

Ensure that the worker bootstrap and lifecycle are configured according to the NestJS application type and the installed `@nestjs/bullmq` version.

# 🗁 Graceful Shutdown

Workers should be allowed to finish or safely release active work when an application shuts down.

Enable NestJS shutdown hooks:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableShutdownHooks();

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

NestJS BullMQ integration manages worker lifecycle through its providers. Graceful shutdown behavior should be tested with the actual deployment environment and termination timeout.

For containerized deployments, configure an appropriate termination grace period so workers have time to shut down cleanly.

# 🗁 Run Redis with Docker Compose

For local development, create a `compose.yaml` file:

```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: background-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  redis_data:
```

Start Redis:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs -f redis
```

Stop the service:

```bash
docker compose down
```

The named volume preserves Redis data across container recreation. Redis persistence and backup configuration should be designed according to the durability requirements of the queue workload.

# 🗁 Production Considerations

A production background processing system requires more than simply adding jobs to Redis.

**Reliability**

* Configure retry limits and backoff strategies.
* Make processors idempotent.
* Handle permanent and temporary failures differently.
* Retain failed jobs long enough for investigation.
* Monitor queue growth and processing latency.
* Define recovery procedures for stuck or repeatedly failing jobs.

**Security**

* Restrict Redis network access.
* Use authentication and TLS where supported by the Redis deployment.
* Store credentials in a secrets manager.
* Validate all job payloads.
* Avoid storing passwords, access tokens, or unnecessary personal information in job data.
* Protect queue dashboards and operational endpoints.

**Performance**

* Tune worker concurrency based on CPU, memory, and external service limits.
* Use separate queues for workloads with different resource requirements.
* Avoid excessively large job payloads.
* Store large files in object storage and pass references through jobs.
* Apply provider rate limits.
* Monitor queue waiting time and job processing duration.

**Operations**

* Use structured logs.
* Include job IDs and correlation IDs in logs.
* Monitor Redis memory and availability.
* Define queue retention policies.
* Configure graceful shutdown.
* Test recovery after worker and Redis restarts.
* Scale workers independently from API instances.

# 🗁 Common Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Performing long tasks inside HTTP requests | Slow API responses and timeouts | Enqueue work asynchronously |
| Not configuring retries | Temporary failures become permanent | Configure attempts and backoff |
| Swallowing processor exceptions | Failed work may appear successful | Re-throw errors after logging |
| Processing duplicate jobs | Repeated side effects | Use idempotency controls |
| Storing large files in Redis jobs | High memory usage | Store files externally and pass references |
| Running too many concurrent jobs | Resource exhaustion or rate limiting | Tune worker concurrency |
| Removing failed jobs immediately | Difficult troubleshooting | Retain failed jobs |
| Exposing queue monitoring publicly | Operational data leakage | Protect monitoring endpoints |
| Ignoring graceful shutdown | Interrupted processing | Enable and test shutdown hooks |
| Treating job acceptance as completion | Incorrect API status reporting | Return `202 Accepted` and track job status |

# 🗁 Troubleshooting

**Redis connection refused**

Possible causes:

* Redis is not running.
* The host or port is incorrect.
* Docker port mapping is missing.
* A firewall blocks the connection.

Check Redis:

```bash
redis-cli ping
```

Check Docker:

```bash
docker ps
docker logs background-redis
```

Verify environment variables:

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

If the NestJS application runs inside Docker Compose, `127.0.0.1` refers to the application container itself. Use the Redis service name instead:

```env
REDIS_HOST=redis
REDIS_PORT=6379
```

**Jobs remain in waiting state**

Check:

* Whether a worker is running.
* Whether the processor is registered.
* Whether the worker connects to the same Redis instance.
* Whether the queue names match.
* Whether the worker has available concurrency.

**Jobs repeatedly fail**

Inspect the job's `failedReason`, worker logs, and `attemptsMade`.

Check external dependencies such as SMTP, databases, and third-party APIs.

Do not configure unlimited retries for permanently invalid jobs.

**Jobs execute more than once**

Check whether retries, duplicate producers, or worker recovery are involved.

Implement idempotency at the business operation level.

**Jobs are delayed unexpectedly**

Check:

* Worker availability.
* Queue backlog.
* Redis health.
* Delay configuration.
* Scheduler configuration and timezone assumptions.

**Redis memory usage grows continuously**

Review job retention policies, queue volume, payload sizes, and Redis memory metrics.

Remove unnecessary completed jobs according to a deliberate retention policy rather than deleting operational evidence indiscriminately.

# 🗁 Testing Checklist

* [ ] Redis starts and accepts connections.
* [ ] NestJS connects to Redis successfully.
* [ ] The queue is registered in the correct module.
* [ ] The API accepts valid job requests.
* [ ] Invalid request payloads are rejected.
* [ ] Jobs appear in the queue.
* [ ] Workers process jobs successfully.
* [ ] Failed jobs are retried.
* [ ] Permanent failures are recorded.
* [ ] Delayed jobs execute after their configured delay.
* [ ] Job status can be retrieved.
* [ ] Job progress is updated for long-running tasks.
* [ ] Duplicate processing is handled safely.
* [ ] Queue monitoring endpoints are protected.
* [ ] Workers shut down gracefully.
* [ ] Redis persistence and recovery behavior are tested.
* [ ] Logs include job and correlation identifiers.

# 🗁 Further Improvements

After implementing the basic queue, consider adding:

* A dedicated worker application.
* BullMQ QueueEvents for centralized lifecycle monitoring.
* A queue dashboard such as Bull Board.
* Separate queues for email, reports, and file processing.
* Dead-letter or manual recovery workflows.
* Database-backed idempotency records.
* Transactional outbox pattern for reliable event publishing.
* Distributed tracing and metrics.
* Rate limiting for external providers.
* Integration tests using a real Redis instance.

# 🗁 Official Documentation

* [NestJS Queues](https://docs.nestjs.com/techniques/queues)
* [BullMQ Documentation](https://docs.bullmq.io/)
* [BullMQ NestJS Integration](https://docs.bullmq.io/guide/nestjs)
* [BullMQ Workers](https://docs.bullmq.io/guide/workers)
* [BullMQ Retries](https://docs.bullmq.io/guide/retrying-failing-jobs)
* [BullMQ Job Schedulers](https://docs.bullmq.io/guide/job-schedulers)
* [Redis Documentation](https://redis.io/docs/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)

# 🗁 Summary

Background jobs improve application responsiveness by moving time-consuming tasks outside the HTTP request-response lifecycle.

With NestJS, BullMQ, and Redis, an application can enqueue jobs, process them asynchronously, retry temporary failures, schedule delayed or recurring work, monitor job status, and scale workers independently.

The most important production principles are reliable job processing, idempotency, controlled retries, secure queue access, observability, and graceful shutdown.
