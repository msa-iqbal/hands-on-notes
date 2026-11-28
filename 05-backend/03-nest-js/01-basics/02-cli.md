# NestJS CLI

The NestJS Command Line Interface (CLI) is a development tool that helps create, configure, generate, and manage NestJS applications.

Instead of manually creating every project file, module, controller, and service, developers can use CLI commands to generate consistent application structures.

The NestJS CLI supports:

* Creating new NestJS projects.
* Generating modules.
* Generating controllers.
* Generating services.
* Generating other application components.
* Running development servers.
* Building production applications.
* Running tests.
* Managing project configurations.

# 🗁 What Is NestJS CLI?

NestJS CLI is an official command-line tool for working with NestJS applications.

It automates repetitive development tasks and follows NestJS architectural conventions.

For example, instead of manually creating a module:

```typescript
import { Module } from "@nestjs/common";

@Module({
  controllers: [],
  providers: [],
})
export class UsersModule {}
```

You can generate it using:

```bash
nest generate module users
```

The CLI creates the module file and can update the root module to register it.

# 🗁 Installing NestJS CLI

Install the NestJS CLI globally using npm:

```bash
npm install -g @nestjs/cli
```

Verify the installation:

```bash
nest --version
```

Display available commands:

```bash
nest --help
```

The globally installed CLI allows you to run `nest` commands from different project directories.

You can also use package-manager alternatives such as pnpm or Yarn.

# 🗁 Creating a New NestJS Project

Use the `nest new` command to create a new application.

```bash
nest new my-api
```

The CLI creates a new project directory and asks you to choose a package manager.

Available choices commonly include:

* npm
* Yarn
* pnpm

You can also specify the package manager directly:

```bash
nest new my-api --package-manager npm
```

Move into the project directory:

```bash
cd my-api
```

Start the development server:

```bash
npm run start:dev
```

The application usually starts at:

```text
http://localhost:3000
```

# 🗁 Creating a Project with Options

The NestJS CLI supports several options when creating projects.

```bash
nest new my-api --strict
```

The `--strict` option enables stricter TypeScript compiler settings in the generated project.

Specify a package manager:

```bash
nest new my-api --package-manager pnpm
```

Skip Git initialization:

```bash
nest new my-api --skip-git
```

Display the available project-generation options:

```bash
nest new --help
```

Available options can vary between CLI versions. Check the installed CLI help when working with a particular version.

# 🗁 Understanding NestJS CLI Commands

NestJS CLI commands generally follow this pattern:

```bash
nest <command> <name> [options]
```

Examples:

```bash
nest new my-api

nest generate module users

nest generate controller users

nest generate service users

nest build
```

The main commands are:

| Command | Purpose |
| --- | --- |
| `nest new` | Create a new project |
| `nest generate` | Generate application components |
| `nest build` | Build the application |
| `nest start` | Start the application |
| `nest info` | Display environment information |
| `nest update` | Update NestJS packages |
| `nest add` | Add supported schematics or integrations |

# 🗁 Generating Modules

Modules organize related application components.

Generate a module:

```bash
nest generate module users
```

Short form:

```bash
nest g module users
```

Generated file:

```text
src/
├── users/
│   └── users.module.ts
└── app.module.ts
```

Example generated module:

```typescript
import { Module } from "@nestjs/common";

@Module({})
export class UsersModule {}
```

The CLI also registers the generated module in `AppModule` when appropriate.

# 🗁 Generating Controllers

Controllers handle incoming HTTP requests.

Generate a controller:

```bash
nest generate controller users
```

Short form:

```bash
nest g controller users
```

Generated structure:

```text
src/
└── users/
    └── users.controller.ts
```

Example:

```typescript
import { Controller } from "@nestjs/common";

@Controller("users")
export class UsersController {}
```

The CLI also registers the controller with the appropriate module when it can determine the target module.

# 🗁 Generating Services

Services contain reusable application logic.

Generate a service:

```bash
nest generate service users
```

Short form:

```bash
nest g service users
```

Generated file:

```text
src/
└── users/
    └── users.service.ts
```

Example:

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class UsersService {}
```

The CLI normally registers the service as a provider in the relevant module.

# 🗁 Generating Other Components

NestJS CLI can generate several application components.

Examples:

```bash
nest generate guard auth

nest generate interceptor logging

nest generate pipe validation

nest generate filter http-exception

nest generate middleware logger

nest generate gateway events
```

Short forms:

```bash
nest g guard auth

nest g interceptor logging

nest g pipe validation

nest g filter http-exception

nest g middleware logger

nest g gateway events
```

These commands generate component files following NestJS conventions.

# 🗁 Generating a Complete Resource

The resource generator is useful when creating a complete feature.

Run:

```bash
nest generate resource products
```

The CLI asks questions about the resource.

Depending on the selected options, it can generate:

* A module.
* A controller.
* A service.
* DTO files.
* Entity files.
* CRUD endpoint scaffolding.

You can also specify the transport type and CRUD generation options through CLI arguments.

Example:

```bash
nest generate resource products --no-spec
```

This skips the generation of specification files.

A generated resource provides a starting point, not a complete production implementation. You still need to implement business rules, persistence, validation, and authorization.

# 🗁 Understanding CLI Options

The NestJS CLI supports options that modify generated files.

Common examples include:

**Skip specification files**

```bash
nest generate service users --no-spec
```

**Generate a flat structure**

```bash
nest generate service users --flat
```

**Specify a project**

```bash
nest generate service users --project my-api
```

**Display command help**

```bash
nest generate service --help
```

Use the help command to discover the options supported by your installed CLI version.

# 🗁 Running the Application

NestJS projects include predefined npm scripts.

Start the application:

```bash
npm run start
```

Start in development mode with automatic recompilation:

```bash
npm run start:dev
```

Start in debug mode:

```bash
npm run start:debug
```

Start using a previously compiled production build:

```bash
npm run start:prod
```

The corresponding scripts are usually defined in `package.json`.

Example:

```json
{
  "scripts": {
    "build": "nest build",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/main"
  }
}
```

# 🗁 Building the Application

Use the build command:

```bash
nest build
```

The CLI compiles the TypeScript application into JavaScript.

The output is typically placed in the `dist/` directory.

Example:

```text
project/
├── src/
│   ├── app.module.ts
│   └── main.ts
│
├── dist/
│   ├── app.module.js
│   └── main.js
│
├── package.json
└── tsconfig.json
```

Run the compiled application:

```bash
node dist/main.js
```

The exact output structure depends on the TypeScript configuration.

# 🗁 Running Tests

NestJS CLI integrates with the project's testing setup.

Run unit tests:

```bash
npm run test
```

Run tests in watch mode:

```bash
npm run test:watch
```

Run end-to-end tests:

```bash
npm run test:e2e
```

Generate test coverage:

```bash
npm run test:cov
```

Test scripts are configured in `package.json`.

# 🗁 NestJS CLI and Schematics

NestJS CLI uses schematics to generate application files.

A schematic is a template-based code-generation mechanism.

When you execute:

```bash
nest generate service users
```

The CLI uses a service schematic to determine:

* File names.
* Directory structure.
* Class names.
* Imports.
* Decorators.
* Module registration.
* Optional specification files.

This makes generated components consistent across the application.

Developers can also create custom schematics for organization-specific code-generation requirements.

# 🗁 Understanding NestJS CLI Project Configuration

NestJS projects commonly contain a `nest-cli.json` file.

Example:

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true
  }
}
```

Important properties:

| Property | Purpose |
| --- | --- |
| `$schema` | Provides editor configuration support |
| `collection` | Specifies the schematic collection |
| `sourceRoot` | Defines the source directory |
| `compilerOptions` | Configures CLI compilation behavior |

The configuration can contain additional options depending on project requirements.

# 🗁 Useful CLI Commands Reference

| Command | Description |
| --- | --- |
| `nest --version` | Show CLI version |
| `nest --help` | Show general help |
| `nest new my-api` | Create a project |
| `nest g module users` | Generate a module |
| `nest g controller users` | Generate a controller |
| `nest g service users` | Generate a service |
| `nest g resource products` | Generate a feature resource |
| `nest g guard auth` | Generate a guard |
| `nest g interceptor logging` | Generate an interceptor |
| `nest g pipe validation` | Generate a pipe |
| `nest g filter errors` | Generate an exception filter |
| `nest build` | Compile the application |
| `nest start` | Start the application |
| `nest info` | Display environment information |

# 🗁 Practical Example: Creating a Users Feature

Follow these commands to create a basic users feature.

**Create the application**

```bash
nest new my-api
```

**Enter the project directory**

```bash
cd my-api
```

**Generate a users module**

```bash
nest g module users
```

**Generate a users controller**

```bash
nest g controller users
```

**Generate a users service**

```bash
nest g service users
```

The resulting structure:

```text
src/
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   └── users.service.ts
│
├── app.module.ts
└── main.ts
```

Implement the service:

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class UsersService {
  findAll() {
    return [
      { id: 1, name: "John" },
      { id: 2, name: "Sarah" },
    ];
  }
}
```

Implement the controller:

```typescript
import { Controller, Get } from "@nestjs/common";
import { UsersService } from "./users.service";

@Controller("users")
export class UsersController {
  constructor(
    private readonly usersService: UsersService
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

Start the application:

```bash
npm run start:dev
```

Test the endpoint:

```http
GET http://localhost:3000/users
```

Expected response:

```json
[
  {
    "id": 1,
    "name": "John"
  },
  {
    "id": 2,
    "name": "Sarah"
  }
]
```

# 🗁 Best Practices

* Use the official NestJS CLI to generate standard components.
* Keep the CLI updated according to your project compatibility requirements.
* Use meaningful feature names.
* Organize components by application feature.
* Generate specification files when using automated testing.
* Review generated code instead of treating it as finished implementation.
* Use `nest --help` when unfamiliar with a command.
* Keep CLI and framework package versions compatible.
* Commit generated source files, not unnecessary build artifacts.
* Use reproducible dependency installation in CI environments.

# 🗁 Key Takeaways

* NestJS CLI is the official command-line tool for NestJS development.
* `nest new` creates a new NestJS application.
* `nest generate` creates application components.
* `nest g` is a shorthand for `nest generate`.
* The resource generator can scaffold complete CRUD features.
* `nest build` compiles the application.
* `nest start` and npm scripts run the application.
* CLI schematics maintain consistent code-generation conventions.
* `nest-cli.json` configures CLI project behavior.
* Generated code should always be reviewed and adapted to application requirements.

NestJS CLI reduces repetitive development work and helps maintain a consistent project architecture. Learning its commands makes building and managing NestJS applications significantly faster.
