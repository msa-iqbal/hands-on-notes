# Facade Pattern

The **Facade Pattern** is a structural design pattern that provides a simplified interface to a complex subsystem.

Instead of requiring clients to interact with multiple classes and understand their internal dependencies, a facade exposes a smaller set of high-level operations that coordinate the subsystem.

The facade does not necessarily replace the subsystem's existing interfaces. It provides a convenient entry point while allowing advanced clients to access lower-level components when needed.

# 🗁 Intent

Provide a unified, simplified interface to a set of interfaces in a subsystem, making the subsystem easier to use.

# 🗁 The Problem

Consider an application that needs to process and upload a video.

The process involves several components:

* Video file validation.
* Metadata extraction.
* Video encoding.
* Thumbnail generation.
* Storage management.
* Database updates.
* Notification delivery.

Without a facade, the client must understand the dependencies and execution order of all these components.

```typescript
const validator = new VideoValidator();
const metadata = new MetadataExtractor();
const encoder = new VideoEncoder();
const thumbnail = new ThumbnailGenerator();
const storage = new VideoStorage();
const repository = new VideoRepository();
const notifier = new NotificationService();

// Client coordinates the entire workflow.
```

This approach creates several problems:

* Clients become tightly coupled to subsystem classes.
* Workflow logic gets duplicated.
* Changes to internal components affect clients.
* Client code becomes difficult to understand.
* Integration and testing become more complicated.

# 🗁 Solution

Introduce a facade that coordinates the subsystem and exposes a high-level operation.

For example:

```typescript
await videoFacade.processAndUpload("video.mp4");
```

The client no longer needs to know how validation, encoding, thumbnail generation, storage, and database operations work internally.

# 🗁 Structure

The Facade Pattern typically contains three participants:

* **Client:** Uses the simplified interface.
* **Facade:** Coordinates subsystem operations.
* **Subsystem:** Contains the actual business logic and implementation classes.

# 🗁 Class Diagram

```mermaid
classDiagram
    class Client {
        +processVideo()
    }

    class VideoFacade {
        -validator
        -metadataExtractor
        -encoder
        -thumbnailGenerator
        -storage
        -repository
        +processAndUpload(path)
    }

    class VideoValidator {
        +validate(path)
    }

    class MetadataExtractor {
        +extract(path)
    }

    class VideoEncoder {
        +encode(path)
    }

    class ThumbnailGenerator {
        +generate(path)
    }

    class VideoStorage {
        +upload(video)
    }

    class VideoRepository {
        +save(metadata)
    }

    Client --> VideoFacade
    VideoFacade --> VideoValidator
    VideoFacade --> MetadataExtractor
    VideoFacade --> VideoEncoder
    VideoFacade --> ThumbnailGenerator
    VideoFacade --> VideoStorage
    VideoFacade --> VideoRepository
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Facade as VideoFacade
    participant Validator
    participant Metadata
    participant Encoder
    participant Thumbnail
    participant Storage
    participant Repository

    Client->>Facade: processAndUpload(path)
    Facade->>Validator: validate(path)
    Validator-->>Facade: Valid
    Facade->>Metadata: extract(path)
    Metadata-->>Facade: Metadata
    Facade->>Encoder: encode(path)
    Encoder-->>Facade: Encoded video
    Facade->>Thumbnail: generate(path)
    Thumbnail-->>Facade: Thumbnail
    Facade->>Storage: upload(video, thumbnail)
    Storage-->>Facade: Storage result
    Facade->>Repository: save(metadata, result)
    Repository-->>Facade: Saved
    Facade-->>Client: Processing result
```

# 🗁 TypeScript Implementation

The following example demonstrates a video-processing subsystem.

**Subsystem components**

```typescript
class VideoValidator {
  validate(path: string): void {
    if (!path.endsWith(".mp4")) {
      throw new Error("Unsupported video format");
    }

    console.log("Video validated");
  }
}

class MetadataExtractor {
  extract(path: string): { filename: string } {
    console.log("Extracting metadata");

    return {
      filename: path.split("/").pop() ?? path
    };
  }
}

class VideoEncoder {
  async encode(path: string): Promise<string> {
    console.log("Encoding video");

    return `encoded-${path}`;
  }
}

class ThumbnailGenerator {
  async generate(path: string): Promise<string> {
    console.log("Generating thumbnail");

    return `thumbnail-${path}.jpg`;
  }
}

class VideoStorage {
  async upload(
    video: string,
    thumbnail: string
  ): Promise<string> {
    console.log("Uploading video and thumbnail");

    return `storage://${video}`;
  }
}

class VideoRepository {
  async save(data: {
    filename: string;
    url: string;
  }): Promise<void> {
    console.log("Saving video metadata", data);
  }
}
```

**Facade implementation**

```typescript
class VideoFacade {
  private readonly validator = new VideoValidator();
  private readonly metadataExtractor = new MetadataExtractor();
  private readonly encoder = new VideoEncoder();
  private readonly thumbnailGenerator = new ThumbnailGenerator();
  private readonly storage = new VideoStorage();
  private readonly repository = new VideoRepository();

  async processAndUpload(path: string): Promise<string> {
    this.validator.validate(path);

    const metadata = this.metadataExtractor.extract(path);

    const encodedVideo = await this.encoder.encode(path);

    const thumbnail = await this.thumbnailGenerator.generate(path);

    const url = await this.storage.upload(
      encodedVideo,
      thumbnail
    );

    await this.repository.save({
      filename: metadata.filename,
      url
    });

    return url;
  }
}
```

**Client code**

```typescript
async function main(): Promise<void> {
  const videoFacade = new VideoFacade();

  const result = await videoFacade.processAndUpload(
    "videos/tutorial.mp4"
  );

  console.log("Video uploaded:", result);
}

main();
```

The client only interacts with `VideoFacade`. The facade coordinates the underlying components and returns the result.

The subsystem classes remain independently usable and do not need to know about the facade.

# 🗁 Dependency Injection with a Facade

For larger applications, dependencies should generally be injected rather than instantiated directly inside the facade.

This improves testability, configuration, and lifecycle management.

```typescript
interface VideoEncoderPort {
  encode(path: string): Promise<string>;
}

interface VideoStoragePort {
  upload(video: string): Promise<string>;
}

class UploadFacade {
  constructor(
    private readonly encoder: VideoEncoderPort,
    private readonly storage: VideoStoragePort
  ) {}

  async uploadVideo(path: string): Promise<string> {
    const encoded = await this.encoder.encode(path);

    return this.storage.upload(encoded);
  }
}
```

Now the facade depends on abstractions rather than concrete implementations.

This makes it easier to replace infrastructure components or inject test doubles.

# 🗁 Real-World Applications

**Application service layer**

A facade can expose high-level operations such as:

* Registering a user.
* Processing an order.
* Completing a payment.
* Publishing an article.
* Generating a report.

**Database operations**

A database facade can coordinate connection management, queries, transactions, and result mapping.

**Payment integration**

A payment facade can coordinate:

* Payment validation.
* Gateway communication.
* Transaction recording.
* Receipt generation.
* Notification delivery.

**Third-party integrations**

A facade can hide the complexity of external APIs and provide a consistent interface to the application.

**Legacy systems**

A facade can provide a modern interface over an older subsystem without requiring an immediate rewrite.

# 🗁 Facade vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Facade | Simplifies access to a complex subsystem |
| Adapter | Converts one interface into another |
| Decorator | Adds responsibilities to an object |
| Proxy | Controls access to another object |
| Mediator | Coordinates communication between objects |

A Facade provides a convenient entry point to a subsystem. A Mediator focuses on managing communication between participating objects and reducing their direct dependencies.

# 🗁 Advantages

* Simplifies complex subsystem interactions.
* Reduces coupling between clients and implementation classes.
* Centralizes workflow coordination.
* Improves readability.
* Makes common operations easier to reuse.
* Helps isolate legacy systems.
* Provides a stable high-level API even when internal implementation changes.

# 🗁 Disadvantages

* Can become a large class if too many responsibilities are added.
* May hide important subsystem capabilities.
* Can become a bottleneck for changes when poorly designed.
* May duplicate orchestration logic across multiple facades.
* Does not automatically eliminate dependencies inside the subsystem.

# 🗁 When to Use

Use the Facade Pattern when:

* A subsystem contains many interacting classes.
* Clients need only a small set of common operations.
* Workflow coordination is repeated across multiple clients.
* You need a simplified API over a complex library.
* You want to isolate application code from a legacy system.
* You need to expose a stable interface over changing internal implementations.

Avoid introducing a facade when the subsystem is already simple and its existing interface is clear.

# 🗁 Best Practices

* Keep the facade focused on coordination.
* Avoid moving all business logic into the facade.
* Prefer dependency injection for complex subsystems.
* Expose high-level operations that represent meaningful workflows.
* Preserve access to lower-level components when advanced use cases require it.
* Keep subsystem components independent of the facade.
* Define clear error-handling and transaction boundaries.
* Split large facades into smaller, domain-specific facades.
* Test orchestration behavior independently from subsystem implementation.

# 🗁 Testing a Facade

Test the facade at the workflow level.

Important test cases include:

* Calls subsystem components in the correct order.
* Passes the correct data between components.
* Returns the expected result.
* Handles validation failures.
* Propagates or translates subsystem errors appropriately.
* Does not continue processing after a required operation fails.
* Correctly handles asynchronous operations.

Mock or substitute subsystem dependencies when testing orchestration logic. Also test important subsystem implementations independently.

# 🗁 Practical Exercise

Build an e-commerce checkout facade.

The subsystem should contain:

* `CartService`: Retrieves cart items.
* `InventoryService`: Checks stock availability.
* `PaymentService`: Processes payments.
* `OrderService`: Creates orders.
* `NotificationService`: Sends order confirmations.

Create a `CheckoutFacade` with this method:

```typescript
interface CheckoutResult {
  orderId: string;
  paymentStatus: "success";
}

class CheckoutFacade {
  async checkout(userId: string): Promise<CheckoutResult> {
    // Coordinate the subsystem operations.
    throw new Error("Not implemented");
  }
}
```

Requirements:

1. Retrieve the user's cart.
2. Validate product availability.
3. Calculate the order total.
4. Process payment.
5. Create the order.
6. Send a confirmation notification.
7. Return the order identifier and payment status.

Add tests for successful checkout, unavailable products, and payment failures.

# 🗁 Knowledge Check

**What is the primary purpose of the Facade Pattern?**

To provide a simplified interface to a complex subsystem.

**Does a facade replace subsystem classes?**

No. It provides a convenient high-level interface while subsystem classes can remain accessible.

**Does a facade need to contain all business logic?**

No. It should primarily coordinate existing subsystem responsibilities.

**How does Facade differ from Adapter?**

Facade simplifies access to a subsystem, whereas Adapter converts an incompatible interface into one expected by a client.

**Can an application have multiple facades?**

Yes. Different facades can expose different workflows or domain-specific entry points.

# 🗁 Key Takeaways

* Facade is a structural design pattern.
* It simplifies interaction with complex subsystems.
* It provides a high-level interface over lower-level components.
* It reduces coupling between clients and subsystem implementations.
* It centralizes common workflow coordination.
* Dependency injection improves facade testability.
* A facade should coordinate responsibilities rather than absorb all business logic.
* It is useful in application services, integrations, legacy systems, and complex workflows.
