# Add JWT Authentication to a NestJS API

JSON Web Token (JWT) authentication allows clients to authenticate with an API using signed tokens instead of maintaining a traditional server-side session for every authenticated user.

A JWT contains claims about an authenticated user. The server signs the token with a secret or private key. The client sends the token with subsequent requests, and the API verifies its signature and validity before allowing access.

This recipe implements:

* User registration.
* Password hashing with bcrypt.
* Login using email and password.
* JWT access-token generation.
* JWT signature and expiration verification.
* Passport JWT Strategy.
* Protected API endpoints.
* Current authenticated user information.
* Role-based authorization foundations.
* Token security and production configuration.

### 🖆 What Is a JSON Web Token?

A JSON Web Token is a compact, URL-safe format for representing claims between parties.

A JWT consists of three Base64URL-encoded sections separated by periods:

```text
header.payload.signature
```

Example structure:

```text
xxxxx.yyyyy.zzzzz
```

The three sections are:

| Section | Purpose |
|---|---|
| Header | Identifies the token type and signing algorithm |
| Payload | Contains claims such as user ID and expiration |
| Signature | Allows the receiver to verify token integrity |

A JWT payload is encoded, not encrypted. Anyone who obtains the token can decode its header and payload.

Never put passwords, secrets, or sensitive personal information inside JWT claims.

### 🖆 JWT Authentication Flow

The typical access-token flow works as follows:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant U as User Database
    participant J as JWT Service

    C->>A: POST /api/auth/login
    A->>U: Find user by email
    U-->>A: User and password hash
    A->>A: Verify password
    A->>J: Sign access token
    J-->>A: Signed JWT
    A-->>C: Return access token
    C->>A: GET /api/users/profile
    Note over C,A: Authorization: Bearer JWT
    A->>J: Verify signature and expiration
    J-->>A: Valid token claims
    A-->>C: Protected resource
```

Unlike session authentication, a basic JWT access-token implementation does not require the server to retrieve a session record for every authenticated request.

# 🗁 Prerequisites

Required tools and knowledge:

| Requirement | Purpose |
|---|---|
| Node.js 20+ | JavaScript runtime |
| NestJS | Backend framework |
| TypeScript | Application language |
| npm | Package management |
| Passport | Authentication middleware |
| JWT | Token-based authentication |
| bcrypt | Password hashing |
| HTTP client | API testing |

The recipe assumes an existing NestJS project with a user module and a user service.

The examples use a user service that provides:

* `create()` to register a user.
* `findByEmail()` to retrieve a user and password hash.
* `findById()` to retrieve a user by identifier.

Use a persistent database in production rather than an in-memory array.

# 🗁 Install Authentication Dependencies

Install the NestJS JWT and Passport packages:

```bash
npm install @nestjs/jwt @nestjs/passport passport passport-jwt bcrypt
```

Install the required TypeScript definitions:

```bash
npm install -D @types/passport-jwt @types/bcrypt
```

Package responsibilities:

| Package | Purpose |
|---|---|
| `@nestjs/jwt` | Provides JWT signing and verification utilities |
| `@nestjs/passport` | Integrates Passport with NestJS |
| `passport` | Authentication middleware |
| `passport-jwt` | Extracts and verifies JWTs |
| `bcrypt` | Hashes and verifies passwords |
| `@types/passport-jwt` | TypeScript definitions |

# 🗁 Understand JWT Claims

JWT claims describe information associated with the token.

Common registered claims include:

| Claim | Meaning |
|---|---|
| `iss` | Token issuer |
| `sub` | Subject, commonly the user ID |
| `aud` | Intended audience |
| `exp` | Expiration timestamp |
| `nbf` | Token must not be used before this timestamp |
| `iat` | Token issuance timestamp |
| `jti` | Unique token identifier |

A typical application access-token payload might contain:

```json
{
  "sub": "user-uuid",
  "email": "john@example.com",
  "role": "user",
  "iat": 1790000000,
  "exp": 1790000900
}
```

The `sub` claim is commonly used to identify the authenticated user.

The `iat` and `exp` claims represent Unix timestamps in seconds.

Do not trust a JWT merely because it can be decoded. Always verify its signature, expiration, issuer, and audience where those claims are part of the application's security policy.

# 🗁 Configure Environment Variables

JWT signing secrets must not be hardcoded in application source code.

Create or update `.env`:

```env
NODE_ENV=development
PORT=3000

JWT_ACCESS_SECRET=replace-with-a-long-random-secret
JWT_ACCESS_EXPIRES_IN=15m

JWT_ISSUER=hands-on-notes-api
JWT_AUDIENCE=hands-on-notes-client
```

Generate a strong random secret:

```bash
openssl rand -base64 48
```

Use the generated value for `JWT_ACCESS_SECRET`.

Create `.env.example`:

```env
NODE_ENV=development
PORT=3000

JWT_ACCESS_SECRET=replace-with-a-secure-secret
JWT_ACCESS_EXPIRES_IN=15m

JWT_ISSUER=hands-on-notes-api
JWT_AUDIENCE=hands-on-notes-client
```

Add environment files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Production secrets should be supplied through a secret manager or secure deployment environment.

# 🗁 Organize the Authentication Module

Use a feature-oriented structure:

```text
src/
├── auth/
│   ├── decorators/
│   │   └── current-user.decorator.ts
│   ├── dto/
│   │   ├── login.dto.ts
│   │   └── register.dto.ts
│   ├── guards/
│   │   └── jwt-auth.guard.ts
│   ├── strategies/
│   │   └── jwt.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   └── auth.service.ts
├── users/
│   ├── dto/
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
├── app.module.ts
└── main.ts
```

Responsibilities:

| Component | Responsibility |
|---|---|
| `AuthController` | Registration and login endpoints |
| `AuthService` | Credential validation and token generation |
| `JwtStrategy` | Extracts and verifies access tokens |
| `JwtAuthGuard` | Protects authenticated endpoints |
| `CurrentUser` decorator | Retrieves the authenticated user from the request |
| `AuthModule` | Registers authentication dependencies |
| `UsersService` | User registration and database access |

# 🗁 Define Authentication DTOs

DTOs define the expected request structure and validate incoming values.

Install validation packages if they are not already available:

```bash
npm install class-validator class-transformer
```

### 🖆 Create the Registration DTO

Create:

`src/auth/dto/register.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MaxLength,
  MinLength,
} from 'class-validator';

export class RegisterDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsEmail()
  @MaxLength(254)
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)
  password: string;
}
```

The password length is limited to 72 bytes for compatibility with bcrypt's input limit. For multibyte characters, validate the actual byte length as well.

### 🖆 Create the Login DTO

Create:

`src/auth/dto/login.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MaxLength,
} from 'class-validator';

export class LoginDto {
  @IsEmail()
  @MaxLength(254)
  email: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(72)
  password: string;
}
```

The login DTO validates the submitted credentials before authentication logic executes.

# 🗁 Implement the Authentication Service

The authentication service is responsible for verifying credentials and generating access tokens.

Create:

`src/auth/auth.service.ts`

```typescript
import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';

import { UsersService } from '../users/users.service';
import { RegisterDto } from './dto/register.dto';

interface AccessTokenPayload {
  sub: string;
  email: string;
}

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async register(registerDto: RegisterDto) {
    const existingUser = await this.usersService.findByEmail(
      registerDto.email,
    );

    if (existingUser) {
      throw new ConflictException(
        'Email address is already registered',
      );
    }

    const passwordHash = await bcrypt.hash(
      registerDto.password,
      12,
    );

    const user = await this.usersService.create({
      name: registerDto.name,
      email: registerDto.email.toLowerCase(),
      passwordHash,
    });

    return {
      id: user.id,
      name: user.name,
      email: user.email,
    };
  }

  async validateUser(email: string, password: string) {
    const user = await this.usersService.findByEmail(
      email.toLowerCase(),
    );

    if (!user) {
      throw new UnauthorizedException(
        'Invalid email or password',
      );
    }

    const passwordMatches = await bcrypt.compare(
      password,
      user.passwordHash,
    );

    if (!passwordMatches) {
      throw new UnauthorizedException(
        'Invalid email or password',
      );
    }

    return {
      id: user.id,
      email: user.email,
      name: user.name,
    };
  }

  async login(user: {
    id: string;
    email: string;
    name: string;
  }) {
    const payload: AccessTokenPayload = {
      sub: user.id,
      email: user.email,
    };

    const accessToken = await this.jwtService.signAsync(
      payload,
    );

    return {
      accessToken,
      tokenType: 'Bearer',
    };
  }
}
```

Important details:

* Passwords are hashed before storage.
* `bcrypt.compare()` verifies submitted credentials.
* The token uses `sub` as the user identifier.
* Password hashes are excluded from the authentication result.
* The API returns a signed access token after successful authentication.

The `UsersService.create()` method in this example is expected to accept a precomputed password hash. If the existing user service hashes passwords internally, do not hash the password twice. Keep password hashing in one clearly defined layer.

The database should enforce unique email addresses to prevent race conditions between checking and inserting users.

# 🗁 Configure the JWT Module

The JWT module provides token signing and verification services.

Create:

`src/auth/auth.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { JwtModule } from '@nestjs/jwt';

import { UsersModule } from '../users/users.module';

import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtStrategy } from './strategies/jwt.strategy';

@Module({
  imports: [
    ConfigModule,
    UsersModule,

    JwtModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],

      useFactory: (configService: ConfigService) => ({
        secret: configService.getOrThrow<string>(
          'JWT_ACCESS_SECRET',
        ),

        signOptions: {
          expiresIn: configService.get<string>(
            'JWT_ACCESS_EXPIRES_IN',
            '15m',
          ) as `${number}${'s' | 'm' | 'h' | 'd'}`,

          issuer: configService.get<string>(
            'JWT_ISSUER',
          ),

          audience: configService.get<string>(
            'JWT_AUDIENCE',
          ),
        },
      }),
    }),
  ],

  controllers: [AuthController],

  providers: [
    AuthService,
    JwtStrategy,
  ],

  exports: [AuthService],
})
export class AuthModule {}
```

`registerAsync()` allows JWT configuration to be loaded through NestJS dependency injection.

`getOrThrow()` prevents the application from starting when the signing secret is missing.

The token expiration, issuer, and audience are configured centrally.

For applications using different signing and verification keys, configure the appropriate private and public keys instead of a shared secret.

# 🗁 Implement the JWT Strategy

The JWT Strategy extracts a bearer token from the request and verifies it.

Create:

`src/auth/strategies/jwt.strategy.ts`

```typescript
import {
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

import { UsersService } from '../../users/users.service';

interface JwtPayload {
  sub: string;
  email: string;
  iat?: number;
  exp?: number;
}

@Injectable()
export class JwtStrategy extends PassportStrategy(
  Strategy,
  'jwt',
) {
  constructor(
    configService: ConfigService,
    private readonly usersService: UsersService,
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),

      ignoreExpiration: false,

      secretOrKey: configService.getOrThrow<string>(
        'JWT_ACCESS_SECRET',
      ),

      issuer: configService.get<string>(
        'JWT_ISSUER',
      ),

      audience: configService.get<string>(
        'JWT_AUDIENCE',
      ),
    });
  }

  async validate(payload: JwtPayload) {
    if (!payload.sub) {
      throw new UnauthorizedException(
        'Invalid access token',
      );
    }

    const user = await this.usersService.findById(
      payload.sub,
    );

    if (!user) {
      throw new UnauthorizedException(
        'User no longer exists',
      );
    }

    return {
      id: user.id,
      email: user.email,
      name: user.name,
    };
  }
}
```

Important configuration:

| Option | Purpose |
|---|---|
| `jwtFromRequest` | Extracts the token from the Authorization header |
| `ignoreExpiration` | Enforces token expiration |
| `secretOrKey` | Verifies the token signature |
| `issuer` | Checks the expected issuer |
| `audience` | Checks the intended token audience |
| `validate()` | Resolves the authenticated application user |

The `validate()` method runs after Passport verifies the token.

Its return value becomes the authenticated user attached to the request.

This example performs a database lookup on every authenticated request. Although JWT verification itself is stateless, retrieving the current user allows the application to detect deleted or disabled accounts and use current account information.

# 🗁 Create the JWT Authentication Guard

Create:

`src/auth/guards/jwt-auth.guard.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

The guard invokes the JWT Strategy before allowing access to the controller.

A valid token allows the request to continue.

Invalid, expired, or missing tokens result in HTTP 401.

# 🗁 Create a Current User Decorator

NestJS controllers often need access to the authenticated user.

Instead of repeatedly accessing `request.user`, create a custom parameter decorator.

Create:

`src/auth/decorators/current-user.decorator.ts`

```typescript
import {
  createParamDecorator,
  ExecutionContext,
} from '@nestjs/common';

import { Request } from 'express';

export interface AuthenticatedUser {
  id: string;
  email: string;
  name: string;
}

export const CurrentUser = createParamDecorator(
  (
    _data: unknown,
    context: ExecutionContext,
  ): AuthenticatedUser => {
    const request = context
      .switchToHttp()
      .getRequest<Request>();

    return request.user as AuthenticatedUser;
  },
);
```

The decorator allows controller methods to receive the authenticated user directly.

Example:

```typescript
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile(
  @CurrentUser() user: AuthenticatedUser,
) {
  return user;
}
```

# 🗁 Implement the Authentication Controller

The authentication controller exposes registration and login endpoints.

Create:

`src/auth/auth.controller.ts`

```typescript
import {
  Body,
  Controller,
  Get,
  Post,
  UseGuards,
} from '@nestjs/common';

import { AuthService } from './auth.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';

import { JwtAuthGuard } from './guards/jwt-auth.guard';

import {
  CurrentUser,
  AuthenticatedUser,
} from './decorators/current-user.decorator';

@Controller('auth')
export class AuthController {
  constructor(
    private readonly authService: AuthService,
  ) {}

  @Post('register')
  register(@Body() registerDto: RegisterDto) {
    return this.authService.register(registerDto);
  }

  @Post('login')
  async login(@Body() loginDto: LoginDto) {
    const user = await this.authService.validateUser(
      loginDto.email,
      loginDto.password,
    );

    return this.authService.login(user);
  }

  @UseGuards(JwtAuthGuard)
  @Get('me')
  getProfile(
    @CurrentUser() user: AuthenticatedUser,
  ) {
    return user;
  }
}
```

The controller exposes:

| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/api/auth/register` | Register a user | Public |
| POST | `/api/auth/login` | Authenticate and obtain a token | Public |
| GET | `/api/auth/me` | Retrieve authenticated user | Required |

The login endpoint verifies credentials before issuing a token.

The current-user endpoint requires a valid JWT.

# 🗁 Register the Authentication Module

Update:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import { AuthModule } from './auth/auth.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: '.env',
    }),

    UsersModule,
    AuthModule,
  ],
})
export class AppModule {}
```

`ConfigModule` must be initialized so the authentication module can retrieve JWT configuration.

# 🗁 Configure Global Validation

Enable request validation in:

`src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';

import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');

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

The validation configuration:

* Removes properties without validation decorators.
* Rejects unexpected request properties.
* Transforms plain request objects into DTO instances.

For a production API, consider validating environment variables during application startup as well.

# 🗁 Protect API Endpoints

The JWT guard can protect an individual endpoint or an entire controller.

### 🖆 Protect a Single Endpoint

Example:

`src/users/users.controller.ts`

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';

import {
  CurrentUser,
  AuthenticatedUser,
} from '../auth/decorators/current-user.decorator';

@Controller('users')
export class UsersController {
  @UseGuards(JwtAuthGuard)
  @Get('profile')
  getProfile(
    @CurrentUser() user: AuthenticatedUser,
  ) {
    return user;
  }
}
```

The endpoint requires:

```text
GET /api/users/profile
```

with a valid bearer token.

### 🖆 Protect an Entire Controller

Apply the guard at controller level:

```typescript
@Controller('users')
@UseGuards(JwtAuthGuard)
export class UsersController {
  // All routes require authentication.
}
```

Every endpoint in that controller now requires a valid JWT unless the application's architecture explicitly provides a public-route mechanism.

### 🖆 Apply a Global Authentication Guard

For applications where most endpoints require authentication, a global guard can reduce repetitive declarations.

Register it using `APP_GUARD`:

```typescript
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';

import { JwtAuthGuard } from './auth/guards/jwt-auth.guard';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

A global guard protects every route by default.

To support public endpoints, implement a custom public-route decorator and update the guard to bypass routes marked as public.

Do not register both a global guard and an equivalent controller-level guard without a reason.

# 🗁 Add Role-Based Authorization

Authentication identifies a user. Authorization determines whether that user can perform an operation.

For example, an API might support:

* `user`
* `admin`
* `manager`

### 🖆 Define User Roles

Create:

`src/auth/enums/role.enum.ts`

```typescript
export enum Role {
  USER = 'user',
  ADMIN = 'admin',
  MANAGER = 'manager',
}
```

The user's role should be stored in a trusted database field.

Do not accept a role directly from a public registration request.

### 🖆 Include the Role in the JWT Payload

Update the access-token payload in `AuthService`:

```typescript
const payload = {
  sub: user.id,
  email: user.email,
  role: user.role,
};
```

The user object must contain a role obtained from trusted server-side data.

### 🖆 Create a Roles Decorator

Create:

`src/auth/decorators/roles.decorator.ts`

```typescript
import { SetMetadata } from '@nestjs/common';

import { Role } from '../enums/role.enum';

export const ROLES_KEY = 'roles';

export const Roles = (...roles: Role[]) =>
  SetMetadata(ROLES_KEY, roles);
```

The decorator stores required roles as route metadata.

### 🖆 Create a Roles Guard

Create:

`src/auth/guards/roles.guard.ts`

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
} from '@nestjs/common';

import { Reflector } from '@nestjs/core';

import { ROLES_KEY } from '../decorators/roles.decorator';
import { Role } from '../enums/role.enum';
import { AuthenticatedUser } from '../decorators/current-user.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
  ) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<
      Role[]
    >(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles || requiredRoles.length === 0) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user as AuthenticatedUser & {
      role?: Role;
    };

    return Boolean(
      user && user.role && requiredRoles.includes(user.role),
    );
  }
}
```

The roles guard reads the required roles from controller or route metadata.

It allows access only when the authenticated user has an allowed role.

### 🖆 Protect an Administrator Endpoint

Example:

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';
import { RolesGuard } from '../auth/guards/roles.guard';

import { Roles } from '../auth/decorators/roles.decorator';
import { Role } from '../auth/enums/role.enum';

@Controller('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
export class AdminController {
  @Get('dashboard')
  @Roles(Role.ADMIN)
  getDashboard() {
    return {
      message: 'Administrator dashboard',
    };
  }
}
```

The request must pass both guards:

1. JWT authentication.
2. Role authorization.

A valid user token without the required administrator role receives HTTP 403.

### 🖆 Understand HTTP Authentication Errors

| Status | Meaning | Example |
|---|---|---|
| 400 | Bad Request | Invalid login DTO |
| 401 | Unauthorized | Missing or invalid JWT |
| 403 | Forbidden | Valid identity without permission |
| 404 | Not Found | Requested resource does not exist |
| 500 | Internal Server Error | Unexpected server failure |

Use 401 for authentication failures and 403 for authorization failures.

# 🗁 Test the JWT Authentication API

Start the application:

```bash
npm run start:dev
```

The API should listen on:

```text
http://localhost:3000
```

### 🖆 Register a User

```bash
curl -i -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

Expected behavior:

* The user is created.
* The password is hashed.
* The response contains public user information.
* The password hash is not exposed.

### 🖆 Login and Obtain an Access Token

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

Example response:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer"
}
```

The actual token is signed by the API and contains the configured claims.

### 🖆 Access a Protected Endpoint

Pass the access token in the Authorization header:

```bash
curl -i http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

The server verifies the token and returns the authenticated user's public information.

### 🖆 Access a Protected User Endpoint

```bash
curl -i http://localhost:3000/api/users/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

The request succeeds when the token is valid and the user still exists.

### 🖆 Test Without a Token

```bash
curl -i http://localhost:3000/api/auth/me
```

Expected response:

```text
HTTP/1.1 401 Unauthorized
```

### 🖆 Test With an Invalid Token

```bash
curl -i http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer invalid-token"
```

The API should reject the request.

### 🖆 Test Invalid Credentials

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "WrongPassword123"
  }'
```

Expected response:

```text
HTTP/1.1 401 Unauthorized
```

Use the same generic error for unknown accounts and incorrect passwords to avoid exposing account existence.

# 🗁 Understand Access Tokens and Refresh Tokens

An access token is a short-lived credential used to access protected API resources.

A refresh token is a longer-lived credential used to obtain a new access token without requiring the user to authenticate again.

A typical token lifecycle is:

```mermaid
flowchart TD
    A[User Login] --> B[Verify Credentials]
    B --> C[Issue Access Token]
    B --> D[Issue Refresh Token]
    C --> E[Access Protected API]
    E --> F{Access Token Valid?}
    F -->|Yes| G[Return Resource]
    F -->|No or Expired| H[Submit Refresh Token]
    H --> I[Validate Refresh Token]
    I --> J{Refresh Token Valid?}
    J -->|Yes| K[Issue New Access Token]
    J -->|No| L[Require Login]
    K --> E
```

Recommended characteristics:

| Property | Access Token | Refresh Token |
|---|---|---|
| Lifetime | Short | Longer |
| Purpose | Access protected resources | Obtain new access tokens |
| Exposure | Sent to API endpoints | Sent only to refresh endpoint |
| Storage | Carefully controlled client storage | Secure storage or HttpOnly cookie |
| Revocation | More difficult without state | Usually tracked and revocable |

A refresh token should not simply be treated as a long-lived access token.

For production systems, use refresh-token rotation, server-side revocation tracking, and reuse detection.

# 🗁 Implement Refresh Token Support

Refresh-token support introduces additional state-management requirements.

A practical implementation uses:

* A separate refresh-token signing secret.
* A longer refresh-token expiration.
* A database record for each active refresh session.
* A hashed refresh token stored in the database.
* Rotation after successful refresh.
* Revocation during logout or suspected compromise.

### 🖆 Configure Refresh Token Environment Variables

Update `.env`:

```env
JWT_ACCESS_SECRET=replace-with-access-secret
JWT_ACCESS_EXPIRES_IN=15m

JWT_REFRESH_SECRET=replace-with-refresh-secret
JWT_REFRESH_EXPIRES_IN=7d
```

Generate independent secrets:

```bash
openssl rand -base64 48
openssl rand -base64 48
```

Never reuse the access-token secret as the refresh-token secret.

### 🖆 Extend the Authentication Service

Inject the refresh-token signing configuration and create separate signing methods.

An illustrative service method:

```typescript
async generateRefreshToken(userId: string) {
  return this.jwtService.signAsync(
    {
      sub: userId,
      tokenType: 'refresh',
    },
    {
      secret: this.configService.getOrThrow<string>(
        'JWT_REFRESH_SECRET',
      ),
      expiresIn: '7d',
    },
  );
}
```

This method assumes `ConfigService` has been injected into the service.

The refresh-token secret must also be used when verifying refresh tokens.

### 🖆 Store Refresh Tokens Securely

Do not store raw refresh tokens in a database.

Instead, store a cryptographic hash associated with:

* User ID.
* Session or device identifier.
* Token expiration.
* Revocation status.
* Creation timestamp.
* Last-used timestamp.

A refresh request should verify the presented token, compare it with the stored hash, revoke the old token, and issue a replacement.

A database transaction should ensure rotation and revocation happen atomically.

### 🖆 Refresh Token Rotation

A secure rotation process looks like this:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database

    C->>A: Submit refresh token
    A->>A: Verify token signature and expiry
    A->>D: Find active refresh-token record
    D-->>A: Stored token hash and session
    A->>A: Compare token hash
    A->>D: Revoke old token
    A->>D: Store new token hash
    A-->>C: Return new access and refresh tokens
```

If a previously rotated refresh token is reused, treat it as a possible compromise and revoke the affected token family or session.

A complete refresh-token implementation also requires secure cookie handling or carefully controlled client-side storage, CSRF protection when cookies are used, and a logout/revocation endpoint.

# 🗁 JWT Security Best Practices

### 🖆 Use Strong Signing Secrets

Use long, cryptographically random secrets for HMAC-based signing.

Do not:

* Hardcode secrets in source code.
* Commit secrets to Git.
* Reuse development secrets in production.
* Use predictable strings or passwords as signing keys.

For systems with multiple services, consider asymmetric signing algorithms such as RS256 or ES256.

With asymmetric signing, the authentication service signs tokens using a private key, while other services verify them using the public key.

### 🖆 Use Short Access-Token Lifetimes

Access tokens should have limited validity.

A common starting point is 5–15 minutes, depending on the application's risk profile and refresh strategy.

Short expiration limits the usefulness of a stolen access token.

### 🖆 Validate Token Claims

Verify:

* Signature.
* Expiration.
* Issuer.
* Audience.
* Expected signing algorithm.
* Required subject claim.
* Token purpose where multiple token types exist.

Do not allow clients to select arbitrary signing algorithms.

### 🖆 Avoid Sensitive JWT Payload Data

JWT payloads are readable by anyone who obtains the token.

Avoid including:

* Passwords.
* Password hashes.
* API secrets.
* Private keys.
* Sensitive personal data.
* Internal security information.

Keep claims minimal.

### 🖆 Protect Token Transport

Use HTTPS for all production authentication requests.

Bearer tokens are credentials: anyone who obtains a valid bearer token can generally use it until it expires or is revoked.

Never transmit access tokens through URL query parameters.

### 🖆 Choose Token Storage Carefully

Possible browser storage approaches have different security characteristics.

| Storage | Characteristics |
|---|---|
| JavaScript memory | Reduces persistence but is lost on reload |
| Local Storage | Persistent and accessible to JavaScript |
| Session Storage | Scoped to a browser tab session and accessible to JavaScript |
| HttpOnly cookie | Not directly accessible to JavaScript; requires CSRF considerations |

No storage mechanism eliminates all threats.

The choice should account for XSS, CSRF, application architecture, and usability requirements.

### 🖆 Implement Token Revocation Where Needed

Basic JWT verification does not automatically provide immediate revocation.

Common strategies include:

* Short-lived access tokens.
* Refresh-token rotation.
* Refresh-session revocation.
* Token deny-lists for high-risk cases.
* User token-version checks.
* Account-level session invalidation.

A token-version field can be used to invalidate tokens issued before a user's security state changed, provided the API checks that value during authentication.

### 🖆 Avoid Logging Credentials

Never log:

* Passwords.
* Access tokens.
* Refresh tokens.
* Authorization headers.
* Signing secrets.
* Sensitive authentication payloads.

Log authentication events using safe identifiers and appropriate security metadata.

# 🗁 Common Problems and Solutions

### 🖆 Invalid Signature

Possible causes:

* The signing secret differs from the verification secret.
* The token was modified.
* The application is using the wrong key.
* Different services use inconsistent JWT configuration.

Ensure token signing and verification use compatible keys and algorithms.

### 🖆 Token Expired

An expired access token should be rejected.

The client should use the refresh-token flow when supported or ask the user to authenticate again.

Do not disable expiration verification to avoid handling expired tokens.

### 🖆 Missing Authorization Header

The JWT extractor expects:

```text
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Check that the client sends the header with the correct scheme and token.

### 🖆 Unauthorized Response for a Valid Token

Check:

* The signing secret.
* Token expiration.
* Issuer and audience configuration.
* Token extraction configuration.
* Passport strategy registration.
* Whether the user still exists.
* Whether the token was issued by the expected authentication service.

### 🖆 JWT Strategy Not Found

Error:

```text
Unknown authentication strategy "jwt"
```

Check that:

* `JwtStrategy` is registered in `AuthModule`.
* The strategy name is `jwt`.
* `PassportModule` is available.
* The authentication module is imported by the application.

### 🖆 TypeScript Configuration Errors

Check that:

* JWT payload interfaces match the actual claims.
* `ConfigService` is imported from `@nestjs/config`.
* Required package type definitions are installed.
* The JWT strategy returns the expected authenticated-user structure.

# 🗁 Testing Recommendations

Automated tests should cover:

* Successful user registration.
* Duplicate email registration.
* Password hashing.
* Successful login.
* Incorrect password rejection.
* JWT issuance.
* JWT signature verification.
* Expired-token rejection.
* Invalid-token rejection.
* Missing-token rejection.
* Protected endpoint access.
* Deleted-user rejection.
* Role-based authorization.
* Refresh-token rotation and revocation, if implemented.

Use unit tests for authentication services and strategies, and end-to-end tests for the complete login and protected-resource flow.

# 🗁 Production Readiness Checklist

* [ ] JWT dependencies installed.
* [ ] Registration and login DTOs implemented.
* [ ] Password hashing configured.
* [ ] User lookup implemented.
* [ ] JWT secrets configured through environment variables.
* [ ] Access-token expiration configured.
* [ ] Issuer and audience configured.
* [ ] JWT module registered.
* [ ] JWT Passport Strategy implemented.
* [ ] JWT authentication guard implemented.
* [ ] Current-user decorator implemented.
* [ ] Registration endpoint implemented.
* [ ] Login endpoint implemented.
* [ ] Protected endpoints tested.
* [ ] Role-based authorization reviewed.
* [ ] HTTPS enforced.
* [ ] Token storage strategy reviewed.
* [ ] Token claims contain no sensitive information.
* [ ] Refresh-token rotation implemented if required.
* [ ] Token revocation strategy defined.
* [ ] Authentication rate limiting configured.
* [ ] Authentication events logged safely.
* [ ] Automated authentication tests passing.

# 🗁 Official Documentation

* [NestJS Authentication](https://docs.nestjs.com/security/authentication)
* [NestJS Authorization](https://docs.nestjs.com/security/authorization)
* [NestJS Guards](https://docs.nestjs.com/guards)
* [NestJS JWT Package](https://github.com/nestjs/jwt)
* [Passport JWT Strategy](https://www.passportjs.org/packages/passport-jwt/)
* [Passport.js Documentation](https://www.passportjs.org/)
* [JSON Web Token Introduction](https://jwt.io/introduction)
* [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
* [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
* [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
