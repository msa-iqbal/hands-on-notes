# Add File Upload to a NestJS API

File upload allows clients to send files such as images, documents, PDFs, and other binary data to a backend API.

NestJS supports file uploads through its integration with Multer and the `@nestjs/platform-express` package.

This recipe covers:

* Configuring multipart/form-data uploads.
* Uploading a single file.
* Uploading multiple files.
* Validating file size and MIME type.
* Creating reusable upload validation.
* Storing files locally.
* Serving uploaded files.
* Uploading files with metadata.
* Handling upload errors.
* Testing file uploads.
* Production storage considerations.

# 🗁 Prerequisites

| Requirement | Purpose |
|---|---|
| Node.js 20+ | Runtime |
| NestJS | Backend framework |
| TypeScript | Application language |
| npm | Package manager |
| Postman or curl | API testing |

A working NestJS application is assumed.

# 🗁 Understand Multipart File Uploads

HTTP file uploads commonly use the `multipart/form-data` content type.

Unlike JSON requests, multipart requests can contain multiple parts, including text fields and binary file data.

Example request:

```http
POST /api/files/upload HTTP/1.1
Content-Type: multipart/form-data
```

A multipart request can contain:

* File content.
* Original filename.
* MIME type.
* Additional form fields.

### 🖆 Upload Request Lifecycle

```mermaid
flowchart TD
    A[Client Selects File] --> B[Multipart Form Request]
    B --> C[NestJS Controller]
    C --> D[Multer Interceptor]
    D --> E[File Validation]
    E --> F{Valid File?}
    F -->|No| G[Return HTTP Error]
    F -->|Yes| H[Store File]
    H --> I[Return File Metadata]
```

Multer processes multipart requests before the controller method executes.

NestJS provides interceptors that integrate Multer with controller parameters.

# 🗁 Install Dependencies

Install the required NestJS platform package if it is not already installed:

```bash
npm install @nestjs/platform-express
```

Install TypeScript definitions for Multer:

```bash
npm install -D @types/multer
```

For a standard NestJS Express application, Multer integration is provided through `@nestjs/platform-express`.

# 🗁 Create an Upload Module

Generate the module, controller, and service:

```bash
nest generate module uploads
nest generate controller uploads
nest generate service uploads
```

Recommended structure:

```text
src/
├── uploads/
│   ├── dto/
│   │   └── upload-metadata.dto.ts
│   ├── validators/
│   │   └── file-validation.constants.ts
│   ├── uploads.controller.ts
│   ├── uploads.service.ts
│   └── uploads.module.ts
├── app.module.ts
└── main.ts

uploads/
└── .gitkeep
```

The `uploads/` directory will store files locally during development.

Create it:

```bash
mkdir -p uploads
```

# 🗁 Configure Local File Storage

NestJS uses Multer storage engines to determine how uploaded files are stored.

Two commonly used storage engines are:

| Storage engine | Description |
|---|---|
| `memoryStorage()` | Keeps uploaded file contents in memory |
| `diskStorage()` | Stores uploaded files on the filesystem |

For local development, disk storage is generally more appropriate than memory storage for files that should persist after a request completes.

### 🖆 Configure Disk Storage

Create:

`src/uploads/uploads.controller.ts`

```typescript
import {
  BadRequestException,
  Controller,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';

import {
  FileInterceptor,
} from '@nestjs/platform-express';

import {
  diskStorage,
} from 'multer';

import {
  extname,
  resolve,
} from 'path';

@Controller('files')
export class UploadsController {
  @Post('upload')
  @UseInterceptors(
    FileInterceptor('file', {
      storage: diskStorage({
        destination: resolve(process.cwd(), 'uploads'),

        filename: (req, file, callback) => {
          const uniqueName =
            `${Date.now()}-${Math.round(Math.random() * 1e9)}`;

          callback(
            null,
            `${uniqueName}${extname(file.originalname).toLowerCase()}`,
          );
        },
      }),
    }),
  )
  uploadFile(
    @UploadedFile() file: Express.Multer.File,
  ) {
    if (!file) {
      throw new BadRequestException('File is required');
    }

    return {
      message: 'File uploaded successfully',
      filename: file.filename,
      originalName: file.originalname,
      size: file.size,
      mimeType: file.mimetype,
    };
  }
}
```

The `FileInterceptor()` accepts the multipart field name.

In this example:

```typescript
FileInterceptor('file')
```

The client must send the uploaded file using the field name `file`.

### 🖆 Understand the Storage Configuration

The `diskStorage()` configuration contains two important properties.

**destination**

Defines where files are stored.

```typescript
destination: resolve(process.cwd(), 'uploads')
```

**filename**

Determines the stored filename.

```typescript
filename: (req, file, callback) => {
  callback(null, `${Date.now()}-${file.originalname}`);
}
```

Using the original filename directly can introduce collisions and unsafe filenames.

A generated storage name is preferable.

The example above uses a timestamp and random suffix. For production systems, use a cryptographically secure random identifier or UUID and avoid relying on the original extension without validating it.

# 🗁 Register the Upload Module

Update:

`src/uploads/uploads.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UploadsController } from './uploads.controller';
import { UploadsService } from './uploads.service';

@Module({
  controllers: [UploadsController],
  providers: [UploadsService],
})
export class UploadsModule {}
```

Register the module in:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UploadsModule } from './uploads/uploads.module';

@Module({
  imports: [
    UploadsModule,
  ],
})
export class AppModule {}
```

# 🗁 Upload a Single File

NestJS provides `FileInterceptor()` and `@UploadedFile()` for single-file uploads.

A reusable controller endpoint can look like this:

```typescript
import {
  Controller,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';

import {
  FileInterceptor,
} from '@nestjs/platform-express';

@Controller('files')
export class UploadsController {
  @Post('single')
  @UseInterceptors(FileInterceptor('file'))
  uploadSingle(
    @UploadedFile() file: Express.Multer.File,
  ) {
    return {
      filename: file.filename,
      originalName: file.originalname,
      size: file.size,
      mimeType: file.mimetype,
    };
  }
}
```

This uses Multer's default storage behavior when no storage engine is configured. By default, Multer stores files in memory.

For persistent local storage, configure `diskStorage()` as shown earlier.

### 🖆 Understand UploadedFile

The `@UploadedFile()` decorator extracts the file processed by the interceptor.

The file object commonly includes:

| Property | Description |
|---|---|
| `fieldname` | Multipart field name |
| `originalname` | Original filename supplied by the client |
| `encoding` | Transfer encoding |
| `mimetype` | Client-provided MIME type |
| `size` | File size in bytes |
| `destination` | Storage directory when using disk storage |
| `filename` | Stored filename when using disk storage |
| `path` | Stored file path when using disk storage |
| `buffer` | File contents when using memory storage |

The availability of storage-related properties depends on the configured Multer storage engine.

# 🗁 Validate Uploaded Files

File validation is essential because clients can submit files with unexpected types, oversized content, or misleading filenames.

Common validation requirements include:

* Maximum file size.
* Allowed MIME types.
* Allowed file extensions.
* Required file presence.
* Application-specific restrictions.

NestJS provides `ParseFilePipe` and built-in file validators.

### 🖆 Configure File Size Validation

Create:

`src/uploads/validators/file-validation.constants.ts`

```typescript
export const MAX_FILE_SIZE = 5 * 1024 * 1024;

export const ALLOWED_IMAGE_MIME_TYPES = [
  'image/jpeg',
  'image/png',
  'image/webp',
];
```

The maximum size is 5 MB.

### 🖆 Use ParseFilePipe

Update the controller:

```typescript
import {
  Controller,
  Post,
  UploadedFile,
  UseInterceptors,
  ParseFilePipe,
  MaxFileSizeValidator,
  FileTypeValidator,
} from '@nestjs/common';

import {
  FileInterceptor,
} from '@nestjs/platform-express';

import {
  MAX_FILE_SIZE,
} from './validators/file-validation.constants';

@Controller('files')
export class UploadsController {
  @Post('image')
  @UseInterceptors(FileInterceptor('file'))
  uploadImage(
    @UploadedFile(
      new ParseFilePipe({
        validators: [
          new MaxFileSizeValidator({
            maxSize: MAX_FILE_SIZE,
          }),
          new FileTypeValidator({
            fileType: /^image\/(jpeg|png|webp)$/,
          }),
        ],
      }),
    )
    file: Express.Multer.File,
  ) {
    return {
      message: 'Image uploaded successfully',
      filename: file.filename,
      size: file.size,
      mimeType: file.mimetype,
    };
  }
}
```

`MaxFileSizeValidator` checks the file size.

`FileTypeValidator` checks the file type using the file metadata and supported file-type detection behavior of the installed NestJS version.

Do not treat the client-provided MIME type as proof that a file is safe. For security-sensitive uploads, inspect file signatures and consider decoding or scanning the content.

### 🖆 Make File Upload Optional

Use `fileIsRequired: false` when an endpoint accepts an optional file.

```typescript
@UploadedFile(
  new ParseFilePipe({
    fileIsRequired: false,
    validators: [
      new MaxFileSizeValidator({
        maxSize: 5 * 1024 * 1024,
      }),
    ],
  }),
)
file?: Express.Multer.File
```

The controller should handle the case where no file is provided.

# 🗁 Validate File Extensions and Signatures

MIME types and extensions alone are insufficient for strong file validation.

A client can rename a file or send misleading multipart metadata.

For stronger validation, inspect the file's actual content.

Install a file-type detection library:

```bash
npm install file-type
```

Example validation service:

```typescript
import {
  Injectable,
  BadRequestException,
} from '@nestjs/common';

import { fileTypeFromFile } from 'file-type';

@Injectable()
export class FileInspectionService {
  async validateImage(filePath: string) {
    const detectedType = await fileTypeFromFile(filePath);

    const allowedTypes = [
      'image/jpeg',
      'image/png',
      'image/webp',
    ];

    if (
      !detectedType ||
      !allowedTypes.includes(detectedType.mime)
    ) {
      throw new BadRequestException(
        'Unsupported or invalid image content',
      );
    }

    return detectedType;
  }
}
```

This example uses file signatures to identify supported formats.

It does not guarantee that an image is harmless. Production systems may also need image decoding, malware scanning, and content-specific validation.

# 🗁 Upload Multiple Files

Use `FilesInterceptor()` to upload multiple files through one multipart field.

Example:

```typescript
import {
  Controller,
  Post,
  UploadedFiles,
  UseInterceptors,
} from '@nestjs/common';

import {
  FilesInterceptor,
} from '@nestjs/platform-express';

@Controller('files')
export class UploadsController {
  @Post('multiple')
  @UseInterceptors(
    FilesInterceptor('files', 10),
  )
  uploadMultiple(
    @UploadedFiles() files: Express.Multer.File[],
  ) {
    return {
      message: 'Files uploaded successfully',
      files: files.map((file) => ({
        filename: file.filename,
        originalName: file.originalname,
        size: file.size,
        mimeType: file.mimetype,
      })),
    };
  }
}
```

The second argument defines the maximum number of files.

In this example:

```typescript
FilesInterceptor('files', 10)
```

The client must submit files under the multipart field name `files`.

### 🖆 Validate Multiple Files

Use `ParseFilePipe` with `ParseFilePipeBuilder` when per-file validation is required.

Example:

```typescript
import {
  Controller,
  Post,
  UploadedFiles,
  UseInterceptors,
  ParseFilePipeBuilder,
} from '@nestjs/common';

import {
  FilesInterceptor,
} from '@nestjs/platform-express';

@Controller('files')
export class UploadsController {
  @Post('images')
  @UseInterceptors(
    FilesInterceptor('files', 10, {
      limits: {
        fileSize: 5 * 1024 * 1024,
      },
    }),
  )
  uploadImages(
    @UploadedFiles(
      new ParseFilePipeBuilder()
        .addMaxSizeValidator({
          maxSize: 5 * 1024 * 1024,
        })
        .addFileTypeValidator({
          fileType: /^image\/(jpeg|png|webp)$/,
        })
        .build({
          fileIsRequired: true,
        }),
    )
    files: Express.Multer.File[],
  ) {
    return {
      message: 'Images uploaded successfully',
      count: files.length,
    };
  }
}
```

Configure Multer limits as well as application-level validators.

Multer limits can reject oversized requests before the application performs additional processing.

# 🗁 Upload Files with Additional Metadata

A multipart request can contain both file content and ordinary form fields.

Example request fields:

```text
file: profile.jpg
title: Profile Picture
description: User profile image
category: avatar
```

Create a DTO:

`src/uploads/dto/upload-metadata.dto.ts`

```typescript
import {
  IsIn,
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';

export class UploadMetadataDto {
  @IsString()
  @MaxLength(100)
  title: string;

  @IsOptional()
  @IsString()
  @MaxLength(500)
  description?: string;

  @IsIn([
    'avatar',
    'document',
    'attachment',
  ])
  category: string;
}
```

Use `@Body()` and `@UploadedFile()` together:

```typescript
import {
  Body,
  Controller,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';

import {
  FileInterceptor,
} from '@nestjs/platform-express';

import { UploadMetadataDto } from './dto/upload-metadata.dto';

@Controller('files')
export class UploadsController {
  @Post('with-metadata')
  @UseInterceptors(
    FileInterceptor('file'),
  )
  uploadWithMetadata(
    @UploadedFile() file: Express.Multer.File,
    @Body() metadata: UploadMetadataDto,
  ) {
    return {
      message: 'Upload completed',
      file: {
        filename: file.filename,
        size: file.size,
      },
      metadata,
    };
  }
}
```

If a global `ValidationPipe` is configured, the DTO fields are validated like other request bodies.

Multipart text fields arrive as strings. Transform numeric or boolean values explicitly when necessary.

# 🗁 Configure Multer Upload Limits

Multer supports limits that help prevent excessive resource consumption.

Example:

```typescript
@UseInterceptors(
  FileInterceptor('file', {
    limits: {
      fileSize: 5 * 1024 * 1024,
      files: 1,
      fields: 10,
      parts: 12,
      fieldNameSize: 100,
      fieldSize: 1024 * 1024,
    },
  }),
)
```

Important limits:

| Option | Purpose |
|---|---|
| `fileSize` | Maximum file size in bytes |
| `files` | Maximum number of uploaded files |
| `fields` | Maximum number of non-file fields |
| `parts` | Maximum number of multipart parts |
| `fieldNameSize` | Maximum field-name size |
| `fieldSize` | Maximum size of a non-file field |

Configure limits based on the application's requirements.

A reverse proxy or API gateway should also enforce appropriate request-size limits.

# 🗁 Serve Uploaded Files

Files stored on disk are not automatically accessible through HTTP.

NestJS can expose a directory using `ServeStaticModule`, or a controller can stream files after authorization checks.

For a simple public static directory, install:

```bash
npm install @nestjs/serve-static
```

Configure:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ServeStaticModule } from '@nestjs/serve-static';
import { resolve } from 'path';

import { UploadsModule } from './uploads/uploads.module';

@Module({
  imports: [
    ServeStaticModule.forRoot({
      serveRoot: '/uploads',
      rootPath: resolve(process.cwd(), 'uploads'),
    }),

    UploadsModule,
  ],
})
export class AppModule {}
```

A file stored as:

```text
uploads/example.jpg
```

can be served through:

```text
http://localhost:3000/uploads/example.jpg
```

This approach is suitable only when files are intentionally public.

Do not expose private documents, identity records, confidential attachments, or user-specific files through an unrestricted static directory.

# 🗁 Serve Private Files Through a Controller

For private files, use an authenticated controller and perform authorization checks before returning file content.

Example:

```typescript
import {
  Controller,
  Get,
  NotFoundException,
  Param,
  Res,
  StreamableFile,
} from '@nestjs/common';

import type {
  Response,
} from 'express';

import {
  createReadStream,
  existsSync,
} from 'fs';

import {
  resolve,
  basename,
} from 'path';

@Controller('private-files')
export class PrivateFilesController {
  @Get(':filename')
  download(
    @Param('filename') filename: string,
    @Res({ passthrough: true }) response: Response,
  ) {
    const safeFilename = basename(filename);

    const filePath = resolve(
      process.cwd(),
      'uploads',
      safeFilename,
    );

    if (!existsSync(filePath)) {
      throw new NotFoundException('File not found');
    }

    response.set({
      'Content-Disposition':
        `attachment; filename="${safeFilename}"`,
    });

    return new StreamableFile(
      createReadStream(filePath),
    );
  }
}
```

This is a basic streaming example. A production implementation must also:

* Authenticate the requesting user.
* Check ownership or access permissions.
* Resolve files using trusted database records rather than arbitrary paths.
* Prevent path traversal.
* Set appropriate content types.
* Handle file read errors.
* Apply download auditing where required.

The `basename()` operation is not a substitute for proper authorization and trusted file-record lookup.

# 🗁 Delete Uploaded Files

Create a service method to remove stored files.

`src/uploads/uploads.service.ts`

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';

import {
  unlink,
} from 'fs/promises';

import {
  resolve,
  basename,
} from 'path';

@Injectable()
export class UploadsService {
  async deleteFile(filename: string) {
    const safeFilename = basename(filename);

    const filePath = resolve(
      process.cwd(),
      'uploads',
      safeFilename,
    );

    try {
      await unlink(filePath);

      return {
        message: 'File deleted successfully',
        filename: safeFilename,
      };
    } catch (error) {
      if (
        error instanceof Error &&
        'code' in error &&
        error.code === 'ENOENT'
      ) {
        throw new NotFoundException('File not found');
      }

      throw error;
    }
  }
}
```

Add a controller endpoint:

```typescript
import {
  Controller,
  Delete,
  Param,
} from '@nestjs/common';

import { UploadsService } from './uploads.service';

@Controller('files')
export class UploadsController {
  constructor(
    private readonly uploadsService: UploadsService,
  ) {}

  @Delete(':filename')
  deleteFile(
    @Param('filename') filename: string,
  ) {
    return this.uploadsService.deleteFile(filename);
  }
}
```

In a real application, deletion should be based on a database record and an authorization check, not merely a filename supplied by the client.

# 🗁 Store File Metadata in a Database

Most production applications store file metadata separately from the file content.

A typical record may contain:

| Field | Description |
|---|---|
| `id` | Unique file identifier |
| `originalName` | Original client filename |
| `storageKey` | Internal storage identifier |
| `mimeType` | Detected or verified content type |
| `size` | File size in bytes |
| `storageProvider` | Local disk, S3, or another provider |
| `uploadedBy` | User who uploaded the file |
| `createdAt` | Upload timestamp |

Example entity:

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
} from 'typeorm';

@Entity('files')
export class FileEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  originalName: string;

  @Column({ unique: true })
  storageKey: string;

  @Column()
  mimeType: string;

  @Column({ type: 'bigint' })
  size: string;

  @Column()
  storageProvider: string;

  @Column()
  uploadedBy: string;

  @CreateDateColumn()
  createdAt: Date;
}
```

The database stores metadata and a storage reference rather than necessarily storing the binary content itself.

The `size` field uses a string here because database drivers may return large integer values as strings to avoid JavaScript precision loss.

# 🗁 Upload Files to Object Storage

Local disk storage is convenient for development, but production applications often use object storage.

Common storage services include:

* Amazon S3.
* Cloudflare R2.
* Azure Blob Storage.
* Google Cloud Storage.
* MinIO.

Object storage provides durable storage that is independent of an individual application server.

### 🖆 Understand the Object Storage Architecture

```mermaid
flowchart TD
    A[Client] --> B[NestJS API]
    B --> C[Authentication and Authorization]
    C --> D[File Validation]
    D --> E[Object Storage]
    E --> F[Storage Key]
    F --> G[Database Metadata]
    G --> H[Upload Response]
```

The API can upload files to storage and save the resulting storage key in the database.

### 🖆 Install AWS S3 Dependencies

For an Amazon S3 integration:

```bash
npm install @aws-sdk/client-s3
```

Configure environment variables:

```env
AWS_REGION=ap-southeast-1
AWS_S3_BUCKET=my-application-files
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
```

For production, prefer IAM roles or another secure credential provider rather than storing long-lived access keys in environment files.

### 🖆 Create an S3 Service

Create:

`src/storage/s3-storage.service.ts`

```typescript
import {
  Injectable,
} from '@nestjs/common';

import {
  S3Client,
  PutObjectCommand,
} from '@aws-sdk/client-s3';

import { randomUUID } from 'crypto';

@Injectable()
export class S3StorageService {
  private readonly client: S3Client;

  private readonly bucket =
    process.env.AWS_S3_BUCKET;

  constructor() {
    this.client = new S3Client({
      region: process.env.AWS_REGION,
    });
  }

  async upload(
    file: Express.Multer.File,
  ) {
    if (!this.bucket) {
      throw new Error(
        'AWS_S3_BUCKET is not configured',
      );
    }

    const key = `uploads/${randomUUID()}`;

    await this.client.send(
      new PutObjectCommand({
        Bucket: this.bucket,
        Key: key,
        Body: file.buffer,
        ContentType: file.mimetype,
      }),
    );

    return {
      key,
      size: file.size,
      mimeType: file.mimetype,
    };
  }
}
```

This example uses `file.buffer`, which is available when using Multer memory storage.

A disk-storage implementation should use a readable stream or file stream instead of loading the complete file into memory.

For production, also consider:

* Server-side encryption.
* Private bucket policies.
* Content validation.
* Upload size limits.
* Object lifecycle policies.
* Multipart upload for large files.
* Retry behavior.
* Storage access permissions.

# 🗁 Use Memory Storage for Direct Uploads

When forwarding a file directly to an external storage provider, memory storage can be convenient for small files.

Example:

```typescript
import {
  FileInterceptor,
} from '@nestjs/platform-express';

import {
  memoryStorage,
} from 'multer';

@UseInterceptors(
  FileInterceptor('file', {
    storage: memoryStorage(),
    limits: {
      fileSize: 5 * 1024 * 1024,
    },
  }),
)
```

Memory storage exposes the file content through:

```typescript
file.buffer
```

However, concurrent uploads consume application memory.

For larger files or high-traffic systems, use disk-backed temporary storage, streaming approaches, or direct-to-object-storage uploads.

# 🗁 Configure Direct-to-Storage Uploads

For large files, an application can avoid proxying the entire file through the API server.

A common approach is a presigned upload URL.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as NestJS API
    participant S as Object Storage
    C->>A: Request upload URL
    A->>A: Authenticate and authorize
    A->>S: Generate presigned URL
    S-->>A: Presigned URL
    A-->>C: Upload URL and storage key
    C->>S: Upload file directly
    S-->>C: Upload result
    C->>A: Confirm upload
    A->>A: Verify stored object
    A->>A: Save file metadata
    A-->>C: Upload completed
```

The API generates a short-lived URL with restricted permissions.

The client uploads directly to object storage.

This approach reduces API server bandwidth and memory usage.

A production implementation should verify that the object exists, has the expected size, and satisfies the required content validation before marking the upload as complete.

# 🗁 Handle File Upload Errors

Common upload errors include:

| Error | Cause | Solution |
|---|---|---|
| `LIMIT_FILE_SIZE` | File exceeds configured size | Reduce file size or adjust limits |
| `LIMIT_FILE_COUNT` | Too many files | Reduce file count |
| `LIMIT_UNEXPECTED_FILE` | Incorrect multipart field name or unexpected file field | Match the interceptor field name |
| Unsupported file type | File fails validation | Use an allowed format |
| Permission denied | Storage directory is not writable | Correct filesystem permissions |
| Disk full | Insufficient storage | Free space or expand storage |
| Missing file | Client did not provide required file | Include the multipart file field |

### 🖆 Handle Multer Exceptions

Multer errors can occur inside interceptors before the controller method runs.

NestJS exception filters can standardize these responses.

Example:

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpStatus,
} from '@nestjs/common';

import {
  Request,
  Response,
} from 'express';

import {
  MulterError,
} from 'multer';

@Catch(MulterError)
export class MulterExceptionFilter
  implements ExceptionFilter
{
  catch(
    exception: MulterError,
    host: ArgumentsHost,
  ) {
    const context = host.switchToHttp();

    const response = context.getResponse<Response>();

    const messages: Record<string, string> = {
      LIMIT_FILE_SIZE: 'Uploaded file is too large',
      LIMIT_FILE_COUNT: 'Too many files uploaded',
      LIMIT_UNEXPECTED_FILE: 'Unexpected file field',
    };

    response.status(HttpStatus.BAD_REQUEST).json({
      statusCode: HttpStatus.BAD_REQUEST,
      message:
        messages[exception.code] ??
        'File upload failed',
    });
  }
}
```

Apply the filter to an upload endpoint:

```typescript
@UseFilters(MulterExceptionFilter)
@Post('upload')
@UseInterceptors(FileInterceptor('file'))
upload(
  @UploadedFile() file: Express.Multer.File,
) {
  return {
    filename: file.filename,
  };
}
```

Import `UseFilters` from `@nestjs/common`.

This filter handles Multer-specific errors. Validation exceptions and filesystem errors may require separate handling.

# 🗁 Test File Uploads

Start the application:

```bash
npm run start:dev
```

### 🖆 Upload a Single File with curl

```bash
curl -X POST \
  http://localhost:3000/api/files/upload \
  -F "file=@./example.jpg"
```

The `-F` option sends multipart form data.

### 🖆 Upload Multiple Files

```bash
curl -X POST \
  http://localhost:3000/api/files/multiple \
  -F "files=@./image-1.jpg" \
  -F "files=@./image-2.jpg"
```

Both files use the same multipart field name.

### 🖆 Upload a File with Metadata

```bash
curl -X POST \
  http://localhost:3000/api/files/with-metadata \
  -F "file=@./profile.jpg" \
  -F "title=Profile Picture" \
  -F "description=User profile image" \
  -F "category=avatar"
```

### 🖆 Test Invalid File Types

```bash
curl -i -X POST \
  http://localhost:3000/api/files/image \
  -F "file=@./document.pdf"
```

If the endpoint accepts only supported image types, the request should fail.

### 🖆 Test Oversized Files

```bash
dd if=/dev/zero of=large-file.bin \
  bs=1M count=10

curl -i -X POST \
  http://localhost:3000/api/files/image \
  -F "file=@./large-file.bin"
```

The request should be rejected when the configured maximum size is smaller than the uploaded file.

### 🖆 Test in Postman

1. Open Postman.
2. Select the POST method.
3. Enter the upload endpoint.
4. Open the Body tab.
5. Select form-data.
6. Add a field named `file`.
7. Change its type from Text to File.
8. Select a local file.
9. Send the request.

Do not manually set the multipart `Content-Type` header when using Postman or browser FormData. The client must generate the boundary parameter.

# 🗁 Secure File Uploads

File upload endpoints are security-sensitive because they accept untrusted binary content.

### 🖆 Apply Strict File Size Limits

Always configure limits at multiple layers:

* Reverse proxy or API gateway.
* Multer.
* Application-level validation.
* Object storage policies.

Do not rely only on frontend file-size checks.

### 🖆 Validate File Content

Do not trust:

* Original filenames.
* File extensions.
* Client-provided MIME types.
* Browser-side validation.

Use file signatures, format-specific parsers, image decoding, or malware scanning as appropriate.

### 🖆 Generate Server-Side Filenames

Avoid using the original filename as the storage key.

Generate an unpredictable identifier:

```typescript
import { randomUUID } from 'crypto';

const filename = randomUUID();
```

Keep the original filename only as metadata when needed.

### 🖆 Prevent Path Traversal

Never allow a client to select an arbitrary filesystem destination.

Do not concatenate an untrusted filename directly into a filesystem path.

Use trusted storage identifiers, controlled storage directories, and appropriate path handling.

### 🖆 Keep Private Files Private

Do not expose confidential files through public static directories.

Use authenticated download endpoints, authorization checks, or short-lived signed URLs.

### 🖆 Scan Untrusted Documents

For systems accepting PDFs, office documents, archives, or other complex formats, consider malware scanning before making the files available to other users.

### 🖆 Protect Against Resource Exhaustion

Limit:

* File size.
* File count.
* Multipart field count.
* Request body size.
* Concurrent uploads.
* Upload duration.
* Storage consumption.

Apply rate limiting to upload endpoints where appropriate.

### 🖆 Avoid Dangerous Content Serving

When serving uploaded content:

* Set an appropriate `Content-Type`.
* Use `Content-Disposition: attachment` for downloads when appropriate.
* Set `X-Content-Type-Options: nosniff`.
* Avoid serving active user-controlled content from the same origin as the application.
* Consider a separate domain for public user uploads.

# 🗁 Production Deployment Considerations

Local filesystem storage has operational limitations.

In containerized environments, a container's writable filesystem may be temporary and may disappear when the container is replaced.

For production systems:

* Use persistent volumes when local storage is required.
* Prefer object storage for scalable file persistence.
* Keep file metadata in a database.
* Back up files and metadata.
* Monitor storage usage.
* Implement file retention and cleanup policies.
* Use encryption where appropriate.
* Separate public and private storage.
* Configure CDN delivery for public assets.
* Avoid exposing internal storage paths.
* Implement upload auditing.

### 🖆 Docker Storage Considerations

A container should not rely on its writable layer for permanent user uploads.

Example Docker Compose volume:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - uploads_data:/app/uploads

volumes:
  uploads_data:
```

This provides a persistent Docker-managed volume for the upload directory.

The actual application storage path must match `/app/uploads` in the container.

A Docker volume provides persistence beyond an individual container's lifecycle, but it is not a substitute for backups or distributed object storage.

# 🗁 Common Problems and Solutions

### 🖆 File Is Always Undefined

Check that:

* The request uses `multipart/form-data`.
* The multipart field name matches `FileInterceptor()`.
* The controller uses `@UploadedFile()`.
* The request contains an actual file.
* The application uses the Express platform adapter.

### 🖆 Uploaded File Is Not Saved

Check that:

* A disk storage engine is configured.
* The destination directory exists.
* The application has write permission.
* The destination path is correct.
* The filesystem has sufficient free space.

### 🖆 Unsupported Media Type Error

Check that the client sends multipart form data and that the endpoint uses the correct file interceptor.

Do not manually construct a multipart request without its boundary.

### 🖆 File Validation Fails Unexpectedly

Check:

* Actual file size.
* MIME type.
* Allowed file types.
* File signature.
* Installed NestJS version.
* Whether the validation pipe is checking the expected file metadata.

### 🖆 Files Disappear After Deployment

The application may be writing to a temporary container filesystem.

Use persistent volumes or external object storage.

### 🖆 Memory Usage Increases During Uploads

Memory storage keeps file content in RAM.

Use disk storage, streaming, or direct-to-object-storage uploads for larger files.

# 🗁 Production Readiness Checklist

* [ ] Upload module created.
* [ ] Multipart upload endpoint implemented.
* [ ] Single-file upload tested.
* [ ] Multiple-file upload tested.
* [ ] File size limits configured.
* [ ] MIME type validation configured.
* [ ] File signature inspection considered.
* [ ] Server-generated storage names implemented.
* [ ] Upload directory permissions configured.
* [ ] Multipart field and request limits configured.
* [ ] Upload error responses standardized.
* [ ] Private file authorization implemented.
* [ ] File metadata stored in the database.
* [ ] Storage backup strategy configured.
* [ ] Persistent storage configured for deployment.
* [ ] Malware scanning considered for untrusted documents.
* [ ] Upload rate limiting configured.
* [ ] File deletion and retention policies implemented.
* [ ] Unit and integration tests passing.

# 🗁 Official Documentation

* [NestJS File Upload](https://docs.nestjs.com/techniques/file-upload)
* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
* [NestJS Exception Filters](https://docs.nestjs.com/exception-filters)
* [NestJS Serve Static](https://docs.nestjs.com/recipes/serve-static)
* [Multer Documentation](https://github.com/expressjs/multer)
* [Express Documentation](https://expressjs.com/)
* [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/)
* [Amazon S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
