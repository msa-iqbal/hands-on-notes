# Web Development Terms

A comprehensive glossary of terminology used in web development, covering the web platform, browsers, frontend technologies, backend communication, APIs, web architecture, performance, security, and deployment.

# 🗁 Web Fundamentals

| Term | Definition |
|---|---|
| World Wide Web (WWW) | A system of interconnected documents and resources accessed over the Internet using web technologies. |
| Website | A collection of related web pages and resources generally served under a common domain. |
| Web Application | An interactive software application accessed through a web browser or web-based interface. |
| Web Page | A document or resource displayed by a browser, commonly written in HTML. |
| Homepage | The primary or introductory page of a website. |
| Landing Page | A page designed to guide visitors toward a particular action, such as registration or purchasing. |
| Web Portal | A website that provides centralized access to information, services, or applications. |
| Web Platform | The collection of browser technologies, APIs, and standards used to build web applications. |
| Hyperlink | A reference that allows users to navigate from one resource to another. |
| Hypertext | Text containing links to other documents or resources. |
| Hypermedia | An extension of hypertext that includes links to multimedia resources. |
| Internet | The global network of interconnected computer networks. |
| Intranet | A private network used within an organization. |
| Extranet | A controlled private network that provides selected external users with access to organizational resources. |
| Client | A program or device that requests services or resources from another system. |
| Server | A system or application that provides resources or services to clients. |
| User Agent | Software that accesses web resources on behalf of a user, commonly a browser. |
| Web Browser | Software used to retrieve, interpret, and display web content. |
| Search Engine | A service that discovers, indexes, and retrieves web pages based on search queries. |
| Web Standard | A specification or recommendation defining interoperable web technologies and behavior. |

# 🗁 Web Protocols and Communication

| Term | Definition |
|---|---|
| HTTP | Hypertext Transfer Protocol, an application-layer protocol used to transfer web resources. |
| HTTPS | HTTP secured using TLS to provide encryption, integrity, and server authentication. |
| HTTP/1.1 | An HTTP version supporting persistent connections, request pipelining, and textual message framing. |
| HTTP/2 | An HTTP version using binary framing, multiplexed streams, and header compression. |
| HTTP/3 | An HTTP version that uses QUIC over UDP instead of TCP. |
| Request | A message sent by a client to request an operation or resource from a server. |
| Response | A message returned by a server after processing a request. |
| Request Method | The HTTP method describing the intended operation, such as GET, POST, PUT, PATCH, or DELETE. |
| GET | An HTTP method primarily used to retrieve a resource. |
| POST | An HTTP method commonly used to submit data or request resource creation or processing. |
| PUT | An HTTP method generally used to create or replace the state of a target resource. |
| PATCH | An HTTP method used to apply partial modifications to a resource. |
| DELETE | An HTTP method used to request removal of a resource. |
| HEAD | An HTTP method that requests response headers without response content. |
| OPTIONS | An HTTP method used to discover communication options supported by a resource or server. |
| TRACE | An HTTP method used for diagnostic loop-back operations; commonly disabled for security reasons. |
| CONNECT | An HTTP method used to establish a tunnel, commonly through a proxy. |
| HTTP Header | A field in an HTTP message that carries metadata about the request or response. |
| Request Header | An HTTP header providing information about a request or client. |
| Response Header | An HTTP header providing information about a response or server. |
| Header Field | A named metadata field in an HTTP message. |
| HTTP Body | The optional content carried in an HTTP message. |
| HTTP Status Code | A three-digit code indicating the result or processing state of an HTTP request. |
| Status Line | The HTTP/1.x response-line structure containing the protocol version, status code, and reason phrase. HTTP/2 and HTTP/3 use the `:status` pseudo-header instead. |
| MIME Type | A media type identifying the format of a resource, such as `text/html` or `application/json`. |
| Content-Type | An HTTP header identifying the media type of the message body. |
| Content-Length | An HTTP header indicating the size of message content in bytes when applicable. |
| Content-Encoding | An HTTP header identifying transformations applied to message content, such as gzip or Brotli compression. |
| Accept | An HTTP request header indicating media types a client can process. |
| Authorization | An HTTP request header carrying authentication credentials or authorization information. |
| WWW-Authenticate | An HTTP response header specifying an authentication challenge. |
| Cookie | A small piece of data stored by a browser and sent with matching requests according to cookie rules. |
| Set-Cookie | An HTTP response header used by a server to create or update a browser cookie. |
| Origin | The combination of scheme, host, and port that identifies a web security origin. |
| Same-Origin Policy | A browser security mechanism restricting how documents and scripts from one origin interact with resources from another origin. |
| Cross-Origin Request | A request made from one origin to a different origin. |
| CORS | Cross-Origin Resource Sharing, a mechanism that allows servers to specify which cross-origin requests browsers may permit. |
| Preflight Request | An automatic CORS `OPTIONS` request used by browsers to check whether a cross-origin request is permitted. |
| TLS | Transport Layer Security, a cryptographic protocol that provides secure communication. |
| SSL | Secure Sockets Layer, an obsolete predecessor to TLS. |
| TCP | Transmission Control Protocol, a connection-oriented transport protocol used by HTTP/1.1 and HTTP/2 over TCP. |
| UDP | User Datagram Protocol, a connectionless transport protocol used by QUIC. |
| QUIC | A secure transport protocol built on UDP and used by HTTP/3. |
| WebSocket | A protocol providing persistent, bidirectional communication between a client and server. |
| SSE | Server-Sent Events, a mechanism for servers to send event streams to web clients over HTTP. |
| WebRTC | A collection of technologies enabling real-time peer-to-peer communication, including audio, video, and data. |
| Webhook | An HTTP callback through which a system sends event notifications to another system. |
| Long Polling | A communication technique where a client keeps a request open until data becomes available or a timeout occurs. |
| Polling | Repeatedly requesting a server to check whether new information is available. |

# 🗁 URLs and URI Terminology

| Term | Definition |
|---|---|
| URI | Uniform Resource Identifier, a string identifying a resource. |
| URL | Uniform Resource Locator, a URI that specifies how and where a resource can be accessed. |
| URN | Uniform Resource Name, a URI intended to identify a resource by name within a namespace. |
| Scheme | The URI component specifying the access scheme, such as `https`, `http`, or `mailto`. |
| Protocol | A set of communication rules used by systems to exchange information. |
| Host | The hostname or IP address identifying the network host in a URL. |
| Domain Name | A human-readable name identifying a resource or network location, such as `example.com`. |
| Subdomain | A domain component positioned beneath another domain, such as `api.example.com`. |
| Port | A numeric endpoint identifier used by transport protocols, such as TCP or UDP. |
| Path | The URL component identifying a resource location on a server. |
| Query String | The URL component containing parameters, usually following `?`. |
| Query Parameter | A key-value parameter included in a URL query string. |
| Fragment Identifier | The URL component following `#`, commonly used to reference a section within a resource. |
| Percent Encoding | Encoding characters in a URI using `%` followed by hexadecimal byte values. |
| URL Encoding | Commonly used name for percent encoding applied to URL components or form data. |
| Absolute URL | A URL containing the complete resource location, including its scheme and authority where required. |
| Relative URL | A URL reference resolved against a base URL. |
| Base URL | The URL used to resolve relative URL references. |
| Canonical URL | The preferred URL for a resource, often declared to search engines using a canonical link element. |
| Slug | A readable identifier commonly used in a URL path, such as `web-development-basics`. |
| Deep Link | A link that directs a user to a specific page, resource, or application location rather than only its homepage. |
| Redirect URL | A URL to which a client is instructed to navigate after a redirect response. |

# 🗁 HTML and Document Structure

| Term | Definition |
|---|---|
| HTML | HyperText Markup Language, the standard markup language for structuring web documents. |
| HTML5 | The modern generation of HTML, incorporating semantic elements, multimedia, and browser APIs. |
| Element | A structural component of an HTML document, usually consisting of a start tag, content, and an end tag. |
| Tag | Markup syntax used to define an HTML element. |
| Attribute | Additional information specified in an HTML element's start tag. |
| Attribute Value | The value assigned to an HTML attribute. |
| Text Node | A node containing text within the DOM. |
| Parent Element | An element that directly or indirectly contains another element. |
| Child Element | An element nested inside another element. |
| Sibling Elements | Elements that share the same parent node. |
| Nesting | Placing one HTML element inside another. |
| Semantic HTML | HTML markup that communicates the meaning and purpose of content. |
| Non-Semantic Element | An element that does not inherently describe the meaning of its content, such as `div` or `span`. |
| Metadata | Information describing a document, such as its title, description, character encoding, and viewport settings. |
| DOCTYPE | A declaration identifying the document type and triggering standards mode in browsers. |
| Head Element | The HTML element containing document metadata and references to external resources. |
| Body Element | The HTML element containing the document's visible content. |
| Heading Element | An HTML element used to define a heading, from `h1` through `h6`. |
| Paragraph Element | The HTML `p` element used to represent a paragraph. |
| Anchor Element | The HTML `a` element used to create hyperlinks. |
| Image Element | The HTML `img` element used to embed an image. |
| Form Element | The HTML `form` element used to collect and submit user input. |
| Input Element | The HTML `input` element used to create interactive form controls. |
| Label Element | The HTML `label` element used to associate descriptive text with a form control. |
| Button Element | The HTML `button` element used to create an interactive button. |
| Table Element | The HTML `table` element used to represent tabular data. |
| List Element | An HTML element representing an ordered or unordered collection of items. |
| Ordered List | An HTML `ol` element representing a sequential list. |
| Unordered List | An HTML `ul` element representing a list without an inherent sequence. |
| Description List | An HTML `dl` element representing terms and their descriptions. |
| Div Element | A generic block-level container without inherent semantic meaning. |
| Span Element | A generic inline container without inherent semantic meaning. |
| Void Element | An HTML element that cannot contain child nodes and does not have a closing tag, such as `img` or `br`. |
| Block-Level Layout | A traditional layout concept describing elements that generally begin on a new line and occupy available inline space. Modern CSS display behavior determines actual layout. |
| Inline Element | An element whose default layout participates in the inline formatting context. |
| Data Attribute | A custom HTML attribute prefixed with `data-`, used to store application-specific data. |
| ARIA | Accessible Rich Internet Applications, a set of attributes that communicate accessibility semantics and states. |
| Alt Text | Alternative text describing an image for users who cannot perceive it visually. |
| HTML Entity | A character reference used to represent reserved or special characters in HTML. |
| Character Encoding | A mapping between characters and byte sequences, commonly UTF-8 on the web. |
| UTF-8 | A variable-length Unicode encoding widely used for web documents and data exchange. |
| Responsive Meta Tag | A viewport declaration, commonly used to control mobile browser layout behavior. |
| Template Element | The HTML `template` element used to hold inert markup that can later be instantiated. |
| Custom Element | A user-defined HTML element registered through the browser's Custom Elements API. |
| Shadow DOM | An encapsulated DOM subtree associated with an element, commonly used by Web Components. |

# 🗁 CSS and Styling

| Term | Definition |
|---|---|
| CSS | Cascading Style Sheets, the language used to control the presentation and layout of web documents. |
| Selector | A CSS pattern used to target HTML elements for styling. |
| Declaration | A CSS property and value combination. |
| Declaration Block | A group of CSS declarations enclosed in braces. |
| Property | A CSS styling characteristic, such as `color`, `margin`, or `display`. |
| Value | The setting assigned to a CSS property. |
| Cascade | The process used by CSS to determine which declarations apply when multiple rules compete. |
| Specificity | A selector-weighting mechanism used to resolve competing CSS declarations. |
| Inheritance | The process through which certain CSS property values pass from parent elements to descendants. |
| CSS Box Model | The layout model describing content, padding, border, and margin around an element. |
| Content Box | The area containing an element's actual content. |
| Padding | Space between an element's content and its border. |
| Border | The line or edge surrounding an element's padding and content. |
| Margin | Space outside an element's border. |
| Box Sizing | The CSS mechanism determining how element dimensions account for padding and borders. |
| Display | A CSS property controlling how an element participates in layout. |
| Positioning | The CSS mechanisms used to control element placement, including static, relative, absolute, fixed, and sticky positioning. |
| Flexbox | A one-dimensional CSS layout model for arranging items along a row or column. |
| CSS Grid | A two-dimensional CSS layout system for arranging content in rows and columns. |
| Float | A CSS property historically used to position content beside text and other content. |
| Clear | A CSS property controlling whether an element may appear beside floated elements. |
| Media Query | A CSS condition that applies styles based on viewport or device characteristics. |
| Responsive Design | An approach that adapts layouts and content to different screen sizes and device capabilities. |
| Mobile-First Design | A responsive design strategy that starts with small-screen layouts and progressively enhances larger layouts. |
| Breakpoint | A viewport or layout threshold at which responsive styles change. |
| Pseudo-Class | A CSS selector keyword representing an element state or position, such as `:hover` or `:focus`. |
| Pseudo-Element | A CSS selector keyword targeting a specific part of an element, such as `::before` or `::first-line`. |
| CSS Variable | A custom CSS property declared with `--` and accessed using `var()`. |
| Custom Property | The formal CSS term for a user-defined property that can store reusable values. |
| CSS Function | A functional CSS value such as `calc()`, `min()`, `max()`, or `clamp()`. |
| Transform | A CSS property used to translate, rotate, scale, or skew an element. |
| Transition | A CSS mechanism for animating property changes over a specified duration. |
| Animation | A CSS mechanism for defining and playing sequences of visual property changes. |
| Keyframes | Named stages used to define CSS animation states. |
| Z-Index | A CSS property controlling the stacking order of positioned elements and applicable stacking-context items. |
| Stacking Context | A conceptual layer group that determines how elements are stacked relative to one another. |
| Overflow | A CSS property controlling how content behaves when it exceeds an element's box. |
| Object Fit | A CSS property controlling how replaced content, such as images, fits within its container. |
| Specificity Conflict | A situation where multiple CSS rules compete to style the same element. |
| CSS Reset | A stylesheet that normalizes or removes browser default styles. |
| CSS Normalize | A stylesheet approach that makes default browser styling more consistent while retaining useful defaults. |
| CSS Preprocessor | A tool that extends CSS with features such as variables, nesting, and mixins before generating CSS. |
| Sass | A CSS preprocessor providing variables, nesting, mixins, functions, and other authoring features. |
| Less | A CSS preprocessor that extends CSS with variables, mixins, and other features. |
| PostCSS | A tool for transforming CSS using JavaScript-based plugins. |
| CSS-in-JS | An approach for defining or generating CSS through JavaScript. |
| Utility-First CSS | A styling approach that composes interfaces using small, single-purpose utility classes. |
| Critical CSS | The minimum CSS required to render the initially visible portion of a page. |

# 🗁 JavaScript and Browser Programming

| Term | Definition |
|---|---|
| JavaScript | A programming language widely used to implement interactive behavior in browsers and server-side environments. |
| ECMAScript | The language specification standardized by ECMA International that defines JavaScript's core behavior. |
| ES6 | Common name for ECMAScript 2015, which introduced features such as classes, modules, arrow functions, and `let` and `const`. |
| DOM | Document Object Model, a programming interface representing an HTML or XML document as a node tree. |
| DOM Manipulation | The process of reading or modifying document structure, content, and attributes through DOM APIs. |
| BOM | Browser Object Model, an informal term for browser-provided APIs outside the document itself, including `window`, `location`, and `navigator`. |
| Window Object | The browser global object representing a browsing context. |
| Document Object | The browser object representing the currently loaded document. |
| Event | A browser or application occurrence that code can observe and handle. |
| Event Listener | A callback registered to respond to a particular event. |
| Event Handler | A function or mechanism responsible for processing an event. |
| Event Bubbling | The propagation phase in which an event travels from its target toward ancestor elements. |
| Event Capturing | The propagation phase in which an event travels from ancestor elements toward its target. |
| Event Delegation | A technique that handles events on a common ancestor instead of registering listeners on every child. |
| Event Propagation | The process through which an event moves through the DOM event path. |
| Event Object | An object containing information about an event and its associated behavior. |
| `preventDefault()` | A method that prevents an event's default browser action when cancellation is allowed. |
| `stopPropagation()` | A method that prevents further propagation of an event through the event path. |
| Callback | A function passed to another function to be invoked later. |
| Promise | A JavaScript object representing the eventual fulfillment or rejection of an asynchronous operation. |
| Async/Await | JavaScript syntax that simplifies writing asynchronous code using promises. |
| Fetch API | A browser API used to make HTTP requests and process responses. |
| XMLHttpRequest | A browser API for making asynchronous HTTP requests, predating Fetch. |
| AJAX | Asynchronous JavaScript and XML, a historical term for exchanging data with servers without full-page navigation. |
| JSON | JavaScript Object Notation, a text-based data interchange format. |
| JSON.parse() | A JavaScript method that parses JSON text into a JavaScript value. |
| JSON.stringify() | A JavaScript method that serializes a JavaScript value into JSON text when supported. |
| Local Storage | Browser storage that retains string key-value data across browser sessions for an origin. |
| Session Storage | Browser storage that retains string key-value data for a page session and its browsing context. |
| IndexedDB | A browser database API for storing structured data, including significant amounts of data. |
| Cache API | A browser API for storing and retrieving request-response pairs, commonly used by service workers. |
| Web Storage | The browser storage mechanism comprising local storage and session storage. |
| Service Worker | A background script that can intercept network requests and enable features such as offline support and push notifications. |
| Web Worker | A background JavaScript execution context that runs separately from the main browser thread. |
| Shared Worker | A worker that can be shared by multiple browsing contexts within the same origin and applicable scope. |
| Main Thread | The primary browser thread responsible for tasks such as JavaScript execution, event handling, and much rendering work. |
| Event Loop | The mechanism coordinating JavaScript execution, task queues, and asynchronous callbacks. |
| Microtask Queue | The queue used for microtasks such as promise reactions and mutation observer callbacks. |
| Task Queue | A queue containing scheduled tasks such as timer callbacks and certain event callbacks. |
| MutationObserver | A browser API that observes changes to a DOM tree. |
| IntersectionObserver | A browser API that asynchronously observes the intersection of an element with a root or viewport. |
| ResizeObserver | A browser API that observes changes to an element's dimensions. |
| Geolocation API | A browser API that can provide device location when permission and platform conditions allow it. |
| Clipboard API | A browser API for reading and writing clipboard data subject to security and permission requirements. |
| Web API | A browser-provided programming interface exposed to web applications. |
| Browser API | An API provided by a browser for interacting with browser capabilities or platform features. |
| WebAssembly | A portable binary instruction format designed for efficient execution in supported environments, including browsers. |
| Web Components | A set of browser technologies for creating reusable custom elements with encapsulated structure and behavior. |
| Custom Event | An application-defined DOM event created using browser event APIs. |
| Dynamic Import | A JavaScript feature that loads an ECMAScript module asynchronously using `import()`. |
| Tree Shaking | A build optimization that removes unused code from supported module graphs. |
| Code Splitting | Dividing application code into separate bundles or chunks that can be loaded independently. |
| Lazy Loading | Deferring the loading of resources or modules until they are needed. |
| Debouncing | A technique that delays execution until a sequence of repeated events has stopped for a specified interval. |
| Throttling | A technique that limits how frequently a function can execute. |

# 🗁 Frontend Development

| Term | Definition |
|---|---|
| Frontend | The user-facing part of an application that runs primarily in the browser. |
| UI | User Interface, the controls and visual elements through which users interact with software. |
| UX | User Experience, the overall experience a person has while using a product or service. |
| GUI | Graphical User Interface, an interface based on visual elements such as windows, icons, and controls. |
| SPA | Single-Page Application, a web application that updates content and navigation primarily through client-side code without full document reloads for every route. |
| MPA | Multi-Page Application, an application where navigation commonly loads separate HTML documents from the server. |
| PWA | Progressive Web App, a web application enhanced with capabilities such as installation, offline behavior, and integration with supported platform features. |
| SSR | Server-Side Rendering, generating HTML on the server before delivering it to the browser. |
| CSR | Client-Side Rendering, generating or updating the interface primarily in the browser using JavaScript. |
| SSG | Static Site Generation, generating HTML pages at build time. |
| ISR | Incremental Static Regeneration, a framework-specific approach that regenerates static content after deployment according to configured rules. |
| Hydration | The process of attaching client-side behavior and event handling to server-rendered HTML. |
| Rehydration | A term sometimes used for restoring client-side application behavior from previously rendered or serialized state. |
| Component | A reusable unit of interface structure, styling, and behavior. |
| Component-Based Architecture | An approach that builds interfaces from independent, reusable components. |
| Props | Inputs passed from a parent component to a child component in component-based frameworks. |
| State | Data that determines an application's or component's current behavior and rendered output. |
| State Management | The practice of organizing, updating, and sharing application state. |
| Virtual DOM | An in-memory representation of a UI tree used by some libraries and frameworks to calculate updates. |
| Reconciliation | The process of comparing UI representations and determining the updates required to synchronize the rendered interface. |
| JSX | JavaScript XML, a JavaScript syntax extension commonly used to describe UI structures. |
| TSX | A file format convention for TypeScript source containing JSX syntax. |
| Template Syntax | Framework-specific markup or syntax used to describe dynamic interface structures. |
| Routing | Mapping URLs or navigation states to application views or handlers. |
| Client-Side Routing | Navigation handled primarily by browser-side application code. |
| Server-Side Routing | Navigation handled by server logic that resolves a request to a page or resource. |
| SPA Router | A routing library or mechanism designed for single-page applications. |
| Form Validation | Checking submitted or entered data against required rules and constraints. |
| Controlled Component | A UI component whose important value is managed by application state. |
| Uncontrolled Component | A UI component whose value is primarily managed by the browser or component itself. |
| Accessibility | Designing software so people with different abilities can use it effectively. |
| WCAG | Web Content Accessibility Guidelines, recommendations for making web content more accessible. |
| Keyboard Navigation | The ability to operate an interface using a keyboard instead of a pointer. |
| Focus Management | Controlling and maintaining keyboard focus as users interact with an interface. |
| Responsive UI | An interface that adapts its layout and behavior to different viewport sizes and input capabilities. |
| Design System | A collection of reusable design principles, components, tokens, and usage guidelines. |
| Design Token | A named design value, such as a color, spacing unit, typography scale, or border radius. |
| Component Library | A collection of reusable UI components. |
| UI Framework | A framework providing structure and tools for building user interfaces. |
| Frontend Framework | A framework providing patterns and infrastructure for building browser-based applications. |
| State Container | A centralized or structured mechanism for managing application state. |
| Virtualization | Rendering only the visible portion of a large collection to reduce interface workload. |
| Skeleton Screen | A temporary placeholder layout shown while content is loading. |
| Optimistic UI | An interaction pattern that updates the interface before the server confirms the operation. |
| Error Boundary | A framework feature that catches certain rendering errors in a component subtree and displays fallback UI. |

# 🗁 Backend and Server-Side Web Terms

| Term | Definition |
|---|---|
| Backend | The server-side part of an application responsible for business logic, data processing, and integrations. |
| Server-Side Programming | Writing application logic that executes on a server rather than primarily in a browser. |
| Web Server | Software that handles HTTP requests and serves web resources. |
| Application Server | Software that executes application logic and provides services to clients or other systems. |
| Reverse Proxy | A server that receives client requests and forwards them to one or more backend servers. |
| Forward Proxy | A proxy that makes requests on behalf of clients to external servers. |
| Load Balancer | A system that distributes incoming requests or workloads across multiple servers or instances. |
| API Gateway | An entry point that routes API requests and may provide authentication, rate limiting, transformation, and monitoring. |
| Middleware | Software executed between an incoming request and the final application handler, commonly used for cross-cutting concerns. |
| Request Pipeline | The ordered sequence of processing stages through which a request passes. |
| Route Handler | A function or component responsible for processing requests to a particular route. |
| Controller | An application component that receives requests and coordinates the appropriate application operations. |
| Service Layer | An application layer containing business operations and reusable application logic. |
| Repository Pattern | A design pattern that abstracts data access behind a consistent interface. |
| ORM | Object-Relational Mapping, a technique that maps application objects to relational database structures. |
| Session | Server-side or application-managed state associated with a user's interaction over time. |
| Session ID | An identifier used to associate requests with a session. |
| Stateless Application | An application whose individual requests do not depend on stored session state within a particular server instance. |
| Stateful Application | An application that maintains state across requests or interactions. |
| Authentication | The process of verifying the identity of a user, service, or system. |
| Authorization | The process of determining which actions or resources an authenticated identity may access. |
| Access Control | Policies and mechanisms governing access to application resources and operations. |
| RBAC | Role-Based Access Control, an authorization model that assigns permissions through roles. |
| ABAC | Attribute-Based Access Control, an authorization model that evaluates attributes of users, resources, and requests. |
| JWT | JSON Web Token, a compact token format commonly used to represent claims between parties. |
| OAuth 2.0 | An authorization framework that enables delegated access to protected resources. |
| OpenID Connect | An identity layer built on OAuth 2.0 that provides authentication and identity information. |
| API Key | A credential used to identify or authorize an application or client when accessing an API. |
| Rate Limiting | Restricting the number of requests a client can make within a defined period or quota. |
| Throttling | Controlling request or processing rates to protect system resources or enforce usage policies. |
| Idempotency | A property where repeating the same operation has the same intended effect as performing it once. |
| Background Job | Work executed asynchronously outside the immediate request-response cycle. |
| Job Queue | A system that stores tasks for asynchronous processing by workers. |
| Worker | A process or execution unit that performs background tasks. |
| Cron Job | A scheduled task configured through the cron time-based job scheduler on Unix-like systems. |
| Serverless Computing | A cloud execution model where infrastructure provisioning and scaling are largely managed by a provider. |
| Function as a Service (FaaS) | A serverless model in which small units of code execute in response to events or requests. |
| Edge Computing | Processing data closer to users or data sources rather than exclusively in centralized infrastructure. |
| Edge Function | Code executed on an edge platform, commonly near the requesting user. |
| Cold Start | The initialization delay experienced when a runtime or service instance starts after being inactive or unavailable. |

# 🗁 APIs and Data Exchange

| Term | Definition |
|---|---|
| API | Application Programming Interface, a defined interface through which software systems communicate. |
| Web API | An API exposed over web technologies, commonly through HTTP. |
| REST | Representational State Transfer, an architectural style for distributed systems. |
| REST API | An API designed around REST principles, commonly exposing resources through HTTP methods and URLs. |
| RESTful | Describing an API or system that follows REST architectural constraints. |
| Resource | An identifiable entity or concept exposed by an API, such as a user, product, or order. |
| Resource Representation | A representation of a resource transferred between systems, such as JSON or XML. |
| Endpoint | A specific API or network address through which a service can be accessed. |
| API Contract | The documented agreement describing an API's operations, inputs, outputs, and behavior. |
| API Versioning | A strategy for managing changes to an API while controlling compatibility. |
| OpenAPI | A specification for describing HTTP APIs in a machine-readable format. |
| Swagger | A collection of tools and an ecosystem commonly used to describe, document, and test APIs using OpenAPI. |
| GraphQL | A query language and runtime for APIs that allows clients to request specific data structures. |
| GraphQL Schema | A definition of available GraphQL types, queries, mutations, subscriptions, and their relationships. |
| Query | A GraphQL operation used to retrieve data. |
| Mutation | A GraphQL operation used to modify data. |
| Subscription | A GraphQL operation used to receive ongoing updates from a server. |
| Resolver | A function that provides the data for a GraphQL field. |
| gRPC | A high-performance remote procedure call framework commonly using Protocol Buffers and HTTP/2. |
| RPC | Remote Procedure Call, a communication mechanism that allows one system to invoke operations on another. |
| SOAP | Simple Object Access Protocol, a messaging protocol commonly associated with XML-based web services. |
| XML | Extensible Markup Language, a markup and data representation format. |
| Protocol Buffers | A language-neutral, platform-neutral serialization format developed by Google. |
| Serialization | Converting structured data into a format suitable for storage or transmission. |
| Deserialization | Reconstructing structured data from a serialized representation. |
| Marshalling | Converting data or objects into a representation suitable for communication or storage. |
| Unmarshalling | Reconstructing data or objects from a marshalled representation. |
| Pagination | Dividing a large result set into smaller portions. |
| Offset Pagination | Pagination that uses a starting offset and a page size. |
| Cursor Pagination | Pagination that uses a continuation token or cursor to identify the next portion of results. |
| Filtering | Restricting returned data according to specified conditions. |
| Sorting | Ordering returned data according to one or more fields. |
| API Documentation | Technical information describing API endpoints, parameters, authentication, responses, and errors. |
| API Testing | Testing API behavior, including request validation, response correctness, security, and performance. |
| API Mocking | Simulating an API's behavior without requiring the actual backend service. |
| API Integration | Connecting an application to an external or internal API. |
| Web Service | A software service that exposes functionality or data through a network interface. |
| Data Contract | An agreement defining the structure, meaning, and constraints of exchanged data. |

# 🗁 Web Architecture and Application Design

| Term | Definition |
|---|---|
| Architecture | The high-level organization of an application's components, responsibilities, and interactions. |
| Monolithic Architecture | An architectural approach where major application capabilities are packaged and deployed as one unit. |
| Microservices | An architectural style that structures an application as a collection of independently deployable services. |
| Service-Oriented Architecture (SOA) | An architectural approach that organizes software functionality into interoperable services. |
| Three-Tier Architecture | An architecture separating presentation, application logic, and data storage into three logical tiers. |
| Layered Architecture | An architecture that separates responsibilities into layers with defined dependencies. |
| Clean Architecture | An architectural approach that separates business rules from infrastructure and external frameworks. |
| Hexagonal Architecture | An architecture that isolates application logic behind ports and adapters. |
| Event-Driven Architecture | An architecture in which components communicate through events. |
| Client-Server Architecture | A model in which clients request services and servers provide them. |
| Distributed System | A collection of independent computing components that coordinate over a network. |
| API-First Development | An approach where API contracts are designed before or alongside implementation. |
| Headless Architecture | An architecture separating a content or application backend from its presentation layer. |
| Headless CMS | A content management system that exposes content through APIs without requiring a built-in presentation layer. |
| BFF | Backend for Frontend, a backend service tailored to the needs of a particular frontend application or client. |
| CDN | Content Delivery Network, a geographically distributed system that delivers content from locations closer to users. |
| Edge Network | A distributed network of infrastructure nodes positioned near end users. |
| Origin Server | The server from which a CDN or intermediary retrieves the original resource. |
| Reverse Proxy Cache | A caching layer positioned in front of backend servers. |
| API Composition | Combining data or operations from multiple APIs into a single response or workflow. |
| Service Discovery | A mechanism through which services identify the network locations of other services. |
| Circuit Breaker | A resilience pattern that temporarily blocks calls to a failing dependency to prevent cascading failures. |
| Retry Policy | A defined strategy for repeating failed operations. |
| Timeout | A configured limit on how long an operation may wait before being cancelled or treated as failed. |
| Bulkhead Pattern | A resilience pattern that isolates resources or components so failures do not exhaust the entire system. |
| Fault Tolerance | The ability of a system to continue operating despite certain component failures. |
| High Availability | The ability of a system to remain accessible with minimal downtime. |
| Scalability | The ability of a system to handle increasing workload by adding or improving resources. |
| Horizontal Scaling | Increasing capacity by adding more instances or machines. |
| Vertical Scaling | Increasing capacity by adding resources to an existing machine. |
| Elasticity | The ability to automatically or dynamically adjust resources according to workload demand. |
| Single Point of Failure | A component whose failure can cause a significant part or all of a system to become unavailable. |
| Eventual Consistency | A consistency model in which replicas may temporarily differ but converge if no new updates occur. |
| Strong Consistency | A consistency guarantee in which reads reflect the latest completed write according to the system's consistency model. |
| CAP Theorem | A distributed-systems principle describing trade-offs among consistency, availability, and partition tolerance during network partitions. |

# 🗁 Web Performance and Optimization

| Term | Definition |
|---|---|
| Web Performance | How quickly and efficiently a website or web application loads, responds, and renders. |
| Page Load Time | The time required for a page and its resources to load according to a defined measurement. |
| Time to First Byte (TTFB) | The time between a request being initiated and the first response byte being received. |
| First Contentful Paint (FCP) | The time when the browser first renders content such as text or images. |
| Largest Contentful Paint (LCP) | A Core Web Vital measuring when the largest qualifying visible content element is rendered. |
| First Input Delay (FID) | A historical responsiveness metric measuring the delay before the browser begins processing the first user interaction. |
| Interaction to Next Paint (INP) | A Core Web Vital measuring interaction responsiveness across a page visit. |
| Cumulative Layout Shift (CLS) | A Core Web Vital measuring unexpected visual layout movement. |
| Core Web Vitals | Google's set of user-experience metrics focused on loading, interactivity, and visual stability. |
| Lighthouse | An automated tool for auditing web performance, accessibility, SEO, and related quality areas. |
| PageSpeed Insights | A Google tool that provides Lighthouse lab data and available real-user performance data. |
| WebPageTest | A web performance testing platform that measures page loading behavior under configurable conditions. |
| Performance Budget | A set of limits for resources or performance metrics intended to keep an application efficient. |
| Asset Optimization | Reducing the size or improving the delivery of images, fonts, scripts, stylesheets, and other resources. |
| Minification | Removing unnecessary characters from source files without changing their intended behavior. |
| Compression | Reducing the size of data for storage or transmission. |
| Gzip | A widely used compression format supported by web servers and browsers. |
| Brotli | A compression algorithm commonly used to compress web content. |
| Image Optimization | Reducing image file size while preserving acceptable visual quality. |
| Responsive Images | Images delivered in different sizes or formats based on browser and display requirements. |
| Lazy Loading | Loading resources only when they are approaching or becoming necessary for use. |
| Preloading | Indicating that a resource should be fetched early because it is important to the current page. |
| Prefetching | Fetching resources that may be needed for a future navigation or operation. |
| Preconnecting | Establishing an early connection to an external origin to reduce later connection setup time. |
| Resource Hints | Browser instructions such as preload, prefetch, and preconnect that influence resource loading. |
| Browser Cache | Locally stored responses or resources reused to reduce network requests. |
| HTTP Cache | Caching behavior governed by HTTP cache headers and browser or intermediary policies. |
| Cache-Control | An HTTP header that specifies caching directives. |
| ETag | An HTTP validator identifying a particular version of a resource representation. |
| Last-Modified | An HTTP header indicating when a resource was last modified. |
| Conditional Request | An HTTP request that uses validators or preconditions to control whether a representation is transferred or an operation is performed. |
| Cache Busting | Changing a resource URL or cache key when its content changes to avoid stale cached versions. |
| CDN Caching | Storing resources at content delivery network locations to serve them closer to users. |
| Code Splitting | Separating application code into smaller bundles that can be loaded independently. |
| Bundle | A generated file or group of files containing application code and dependencies. |
| Bundler | A build tool that combines and processes application modules and assets. |
| Tree Shaking | Removing unused exports and code from a build when the tool can safely determine they are unnecessary. |
| Critical Rendering Path | The sequence of steps browsers perform to convert HTML, CSS, and JavaScript into rendered pixels. |
| Render Blocking Resource | A resource that delays rendering until it has been downloaded or processed. |
| JavaScript Execution Time | The time spent executing JavaScript code in a runtime. |
| Long Task | A task that occupies the main thread for an extended period and can delay user interactions and rendering. |
| Main Thread Blocking | A condition where long-running work prevents the browser from promptly handling other main-thread tasks. |
| Memory Leak | A situation where memory that is no longer needed remains retained and cannot be reclaimed. |
| Virtual Scrolling | A technique that renders only a limited visible subset of a large list. |

# 🗁 Web Security

| Term | Definition |
|---|---|
| Web Security | The practices and technologies used to protect websites, web applications, users, and data. |
| HTTPS Encryption | Protection of HTTP communication through TLS encryption and integrity mechanisms. |
| TLS Certificate | A digital certificate used in TLS to authenticate a server or other certificate subject. |
| Certificate Authority (CA) | An organization or system trusted to issue and sign digital certificates. |
| Public Key Infrastructure (PKI) | A framework of certificates, cryptographic keys, policies, and authorities used to establish trust. |
| Same-Origin Policy | A browser security policy that restricts certain interactions between resources from different origins. |
| CORS Policy | Server-defined rules controlling which cross-origin browser requests may access responses. |
| CSP | Content Security Policy, a browser security mechanism that restricts permitted content sources and execution behavior. |
| HSTS | HTTP Strict Transport Security, a policy instructing browsers to use HTTPS for a domain. |
| XSS | Cross-Site Scripting, a vulnerability where untrusted content is executed as script in another user's browser context. |
| Reflected XSS | An XSS vulnerability where attacker-controlled input is immediately included in a server response. |
| Stored XSS | An XSS vulnerability where malicious content is stored and later served to users. |
| DOM-Based XSS | An XSS vulnerability caused by unsafe client-side handling of data that reaches a dangerous DOM or script sink. |
| CSRF | Cross-Site Request Forgery, an attack that tricks an authenticated browser into making an unwanted request. |
| SSRF | Server-Side Request Forgery, an attack that causes a server to make requests to unintended destinations. |
| SQL Injection | A vulnerability where untrusted input alters the structure of a SQL query. |
| Command Injection | A vulnerability where untrusted input influences commands executed by an operating system or shell. |
| Clickjacking | An attack that tricks users into interacting with hidden or disguised interface elements. |
| Open Redirect | A vulnerability where an application redirects users to an attacker-controlled destination. |
| Path Traversal | An attack that manipulates file paths to access files outside an intended directory. |
| Directory Traversal | Another name for path traversal, commonly involving manipulation of directory components. |
| Authentication Bypass | A vulnerability or attack that allows access without completing the required authentication process. |
| Session Hijacking | Taking control of another user's authenticated session. |
| Session Fixation | An attack where a victim is made to authenticate using a session identifier known to an attacker. |
| Brute-Force Attack | Repeatedly attempting credentials or keys until a valid value is found. |
| Credential Stuffing | Using previously exposed username and password combinations against other services. |
| Password Hashing | Transforming passwords using a password-hashing algorithm before storage. |
| Salt | Random or unique data added to a password before hashing to prevent identical passwords from producing identical stored hashes. |
| CSRF Token | A value used to help verify that a state-changing request originated from an expected application interaction. |
| Secure Cookie | A cookie marked with the `Secure` attribute so browsers send it only over secure connections. |
| HttpOnly Cookie | A cookie marked with the `HttpOnly` attribute so ordinary JavaScript cannot access it through `document.cookie`. |
| SameSite Cookie | A cookie configured with the `SameSite` attribute to control cross-site sending behavior. |
| Input Validation | Checking that input satisfies expected format, type, length, and business rules. |
| Output Encoding | Transforming data for safe insertion into a particular output context. |
| Sanitization | Removing or transforming unsafe input according to a defined policy. |
| Least Privilege | Giving users, services, and processes only the permissions necessary for their tasks. |
| Security Header | An HTTP response header used to configure browser security behavior. |
| Subresource Integrity (SRI) | A browser feature that verifies fetched resources against cryptographic hashes declared in markup. |
| Dependency Scanning | Analyzing application dependencies for known vulnerabilities or policy violations. |
| Vulnerability | A weakness that could be exploited to compromise a system or its data. |
| Exploit | A technique or code that takes advantage of a vulnerability. |
| WAF | Web Application Firewall, a security control that filters or monitors HTTP traffic to protect web applications. |
| Bot Protection | Techniques used to detect, limit, or manage automated traffic. |
| Rate Limiting | Restricting request frequency to reduce abuse and protect resources. |
| DDoS | Distributed Denial of Service, an attack that uses multiple systems or sources to overwhelm a service. |
| Threat Modeling | A structured process for identifying threats, attack surfaces, and appropriate security controls. |

# 🗁 SEO and Web Discoverability

| Term | Definition |
|---|---|
| SEO | Search Engine Optimization, improving a website's visibility in organic search results. |
| SERP | Search Engine Results Page, the page displayed after a search query. |
| Organic Search | Search traffic originating from unpaid search results. |
| Keyword | A word or phrase used by people when searching for information. |
| Search Intent | The underlying goal behind a user's search query. |
| Crawling | The process by which search engine bots discover and retrieve web pages. |
| Indexing | The process of analyzing and storing discovered content for search retrieval. |
| Crawler | Automated software that visits and discovers web pages. |
| Search Bot | An automated program used by a search engine to access web resources. |
| Robots.txt | A text file that communicates crawler access rules for a website. |
| XML Sitemap | An XML document listing URLs and optional metadata to help search engines discover content. |
| Canonical Tag | An HTML link element declaring the preferred URL for a page. |
| Meta Description | A metadata field describing a page, sometimes used as the search-result snippet. |
| Title Tag | The HTML `title` element that defines a document's title. |
| Structured Data | Machine-readable information describing entities and relationships on a web page. |
| Schema.org | A collaborative vocabulary for structured data used by search engines and other systems. |
| Rich Result | An enhanced search result that may display additional information derived from structured data or other search features. |
| Open Graph | A metadata protocol used to control how web pages are represented when shared on supported platforms. |
| Twitter Card | Metadata used by supported social platforms to generate rich link previews; the platform is now branded X. |
| Breadcrumb | A navigation aid showing a page's position within a website hierarchy. |
| Internal Link | A hyperlink connecting pages within the same website. |
| External Link | A hyperlink pointing to a resource on another website or domain. |
| Backlink | A link from another website pointing to a particular page. |
| Anchor Text | The visible text used for a hyperlink. |
| Link Equity | An SEO concept describing the potential value passed through links. |
| 404 Page | A page or response displayed when a requested resource cannot be found. |
| Redirect | A response or navigation instruction that sends a client to another URL. |
| 301 Redirect | An HTTP permanent redirect status code. |
| 302 Redirect | An HTTP temporary redirect status code. |
| 307 Redirect | A temporary HTTP redirect that preserves the request method and content. |
| 308 Redirect | A permanent HTTP redirect that preserves the request method and content. |
| Core Web Vitals | Performance and user-experience metrics used by Google as part of its page experience assessment. |
| Mobile-Friendliness | The suitability of a website's content and layout for mobile devices. |
| Duplicate Content | Substantially similar content available at multiple URLs or locations. |
| International SEO | SEO practices for targeting users in different countries or language regions. |
| Hreflang | An HTML attribute used to indicate language and regional alternatives for pages. |
| Pagination SEO | Search optimization considerations for paginated content and its discoverability. |

# 🗁 Browser Rendering and Web Internals

| Term | Definition |
|---|---|
| Browser Engine | The browser subsystem responsible for processing web content and coordinating rendering. |
| Rendering Engine | The subsystem that interprets HTML and CSS and produces visual output. |
| JavaScript Engine | The runtime that parses and executes JavaScript. |
| DOM Tree | The hierarchical representation of a document's nodes. |
| CSSOM | CSS Object Model, a representation of CSS rules and computed styling information. |
| Render Tree | A conceptual representation of visual elements used in the rendering process. |
| Layout | The process of calculating element geometry and positioning. |
| Reflow | A commonly used term for recalculating layout after changes that affect element geometry. |
| Paint | The process of drawing visual elements into rendering surfaces. |
| Compositing | Combining rendered layers into the final displayed image. |
| Rasterization | Converting drawing instructions or vector content into pixels. |
| GPU | Graphics Processing Unit, hardware specialized for graphics and parallel processing tasks. |
| Hardware Acceleration | Using specialized hardware, such as a GPU, to perform selected operations more efficiently. |
| Viewport | The visible area of a web page within a browser window. |
| Device Pixel Ratio | The ratio between physical display pixels and CSS pixels. |
| CSS Pixel | A logical unit used by CSS for layout and measurement. |
| Physical Pixel | An actual pixel on a display device. |
| Repaint | A commonly used term for redrawing visual content without necessarily recalculating layout. |
| Compositor Layer | A rendering layer that can be composited separately from other layers. |
| Browser Cache | A storage mechanism that retains resources to reduce repeated network downloads. |
| Back-Forward Cache (bfcache) | A browser mechanism that can preserve a page's state when navigating backward or forward. |
| Browser Context | An isolated browsing environment, commonly used in browser automation and testing. |
| Browsing Context | A browser environment capable of displaying a document, such as a tab or iframe. |
| Iframe | An HTML element that embeds another browsing context inside a document. |
| Sandboxing | Restricting the capabilities of embedded content or code to reduce security risks. |
| SameSite Context | The relationship between a request's site and the site associated with the target resource. |
| Storage Partitioning | Separating browser storage according to top-level site or other partitioning rules. |
| Third-Party Cookie | A cookie associated with a site or context different from the top-level site being visited. |
| Browser DevTools | Browser developer tools for inspecting, debugging, profiling, and testing web applications. |
| Source Map | A file that maps generated or minified code back to its original source. |
| Network Waterfall | A visualization showing the timing and ordering of network requests. |
| Performance Profiling | Measuring execution and resource usage to identify performance bottlenecks. |

# 🗁 Web Development Tools and Ecosystem

| Term | Definition |
|---|---|
| IDE | Integrated Development Environment, a software application combining code editing and development tools. |
| Code Editor | Software used to write and edit source code. |
| Terminal | A text-based interface for interacting with a command-line environment. |
| CLI | Command-Line Interface, a text-based interface for executing commands. |
| Package Manager | A tool that installs, updates, removes, and manages software packages and dependencies. |
| npm | The default package manager commonly distributed with Node.js, also associated with the npm package registry. |
| pnpm | A Node.js package manager that uses a content-addressable store and efficient dependency linking. |
| Yarn | A JavaScript package manager for managing project dependencies. |
| Node.js | A JavaScript runtime built on the V8 engine that runs JavaScript outside the browser. |
| Deno | A JavaScript, TypeScript, and WebAssembly runtime with built-in development tools. |
| Bun | A JavaScript runtime and toolkit that includes package management, bundling, and testing capabilities. |
| Module | A reusable unit of code with defined imports and exports. |
| Dependency | A software package or component required by another software project. |
| Dev Dependency | A dependency used primarily during development, testing, or building. |
| Lockfile | A file that records resolved dependency versions and related installation information. |
| Semantic Versioning | A versioning convention using MAJOR.MINOR.PATCH numbers to communicate compatibility changes. |
| Build Tool | Software that compiles, transforms, bundles, or otherwise prepares application code. |
| Bundler | A tool that combines modules and assets into deployable output. |
| Transpiler | A tool that transforms source code from one language version or syntax into another. |
| Compiler | A program that translates source code into another representation or executable form. |
| Babel | A JavaScript compiler commonly used to transform modern JavaScript syntax. |
| TypeScript | A programming language that adds static type checking to JavaScript and compiles to JavaScript. |
| Linter | A tool that analyzes source code for potential errors, style violations, and suspicious patterns. |
| Formatter | A tool that automatically applies consistent source-code formatting. |
| ESLint | A configurable JavaScript and TypeScript linting tool. |
| Prettier | A code formatter supporting JavaScript, TypeScript, CSS, HTML, JSON, and other formats. |
| Vite | A frontend build tool and development server designed for fast development workflows. |
| Webpack | A module bundler used to process and bundle application assets. |
| Rollup | A JavaScript module bundler often used for libraries and optimized builds. |
| esbuild | A fast JavaScript and CSS bundler and minifier written in Go. |
| SWC | A fast compiler platform for JavaScript and TypeScript written in Rust. |
| Babel Plugin | A plugin that extends Babel's code transformation capabilities. |
| PostCSS Plugin | A plugin that transforms CSS through the PostCSS processing pipeline. |
| Source Code | Human-readable instructions written in a programming language. |
| Build Artifact | A generated output produced by a build process. |
| Environment Variable | A named value provided to a process through its execution environment. |
| Development Server | A local server used to run and test an application during development. |
| Hot Module Replacement (HMR) | A development feature that replaces updated modules without requiring a full page reload when supported. |
| Live Reload | Automatically refreshing a browser page when source files change. |
| Debugging | The process of identifying, analyzing, and fixing defects in software. |
| Breakpoint | A debugging instruction that pauses execution when a specified location or condition is reached. |
| Unit Test | A test that verifies a small, isolated unit of code. |
| Integration Test | A test that verifies interactions between multiple components or systems. |
| End-to-End Test | A test that validates a complete user workflow through an application. |
| Browser Automation | Using software to control a browser for testing or other automated tasks. |
| Playwright | A browser automation and testing framework supporting major browser engines. |
| Cypress | A web application testing framework commonly used for browser-based end-to-end testing. |
| Selenium | A browser automation ecosystem supporting automated web application testing. |
| Mock Server | A server that simulates the behavior of an actual service for development or testing. |
| Storybook | A development environment for building, documenting, and testing UI components in isolation. |

# 🗁 Web Deployment and Hosting

| Term | Definition |
|---|---|
| Web Hosting | A service that makes websites or web applications accessible over a network. |
| Shared Hosting | Hosting where multiple customers use resources on the same server environment. |
| VPS | Virtual Private Server, a virtualized server environment with allocated resources and administrative control. |
| Dedicated Server | A physical server allocated to one customer or workload. |
| Cloud Hosting | Hosting that uses cloud infrastructure and services to provide application resources. |
| Static Hosting | Hosting that serves prebuilt static assets such as HTML, CSS, JavaScript, and images. |
| Managed Hosting | Hosting where the provider manages some or most infrastructure and operational tasks. |
| Domain Registrar | An organization accredited or authorized to register domain names. |
| DNS | Domain Name System, a distributed naming system that maps domain names to records such as IP addresses. |
| DNS Record | A record in DNS containing information about a domain or hostname. |
| A Record | A DNS record that maps a hostname to an IPv4 address. |
| AAAA Record | A DNS record that maps a hostname to an IPv6 address. |
| CNAME Record | A DNS record that aliases one hostname to another hostname. |
| MX Record | A DNS record specifying mail servers responsible for receiving email for a domain. |
| TXT Record | A DNS record containing text data, commonly used for verification and email authentication policies. |
| NS Record | A DNS record identifying authoritative name servers for a domain or DNS zone. |
| DNS Propagation | The process through which DNS changes become visible across resolvers and caches. |
| TTL | Time to Live, a value controlling how long certain DNS records or cached data may be retained. |
| A Record Lookup | A DNS query that retrieves IPv4 address records for a hostname. |
| DNS Resolver | A service that processes DNS queries and retrieves the requested DNS information. |
| Authoritative DNS Server | A DNS server that provides definitive records for a DNS zone. |
| Reverse DNS | A DNS lookup that maps an IP address to a hostname using reverse lookup records. |
| Domain Name System Security Extensions (DNSSEC) | DNS extensions that provide origin authentication and data integrity for DNS responses. |
| SSL/TLS Termination | The point where encrypted TLS traffic is decrypted, commonly at a load balancer or reverse proxy. |
| Deployment | Releasing an application or version into an environment where it can run. |
| Continuous Integration (CI) | A practice of frequently integrating code changes and validating them through automated processes. |
| Continuous Delivery (CD) | A practice of keeping software in a deployable state through automated build, test, and release preparation processes. |
| Continuous Deployment | A practice of automatically deploying validated changes to production. |
| CI/CD Pipeline | An automated sequence of stages used to build, test, package, and deliver software. |
| Build Pipeline | An automated process that transforms source code into deployable artifacts. |
| Release | A version of software made available for deployment or use. |
| Rollback | Returning an application or deployment to an earlier version or known-good state. |
| Blue-Green Deployment | A deployment strategy that maintains two environments and switches traffic from one to the other. |
| Canary Deployment | A deployment strategy that gradually exposes a new version to a limited portion of traffic or users. |
| Rolling Deployment | A deployment strategy that replaces application instances incrementally. |
| Zero-Downtime Deployment | A deployment approach designed to avoid service interruption during release. |
| Environment | A distinct application runtime context, such as development, staging, or production. |
| Development Environment | An environment used for coding, experimentation, and initial testing. |
| Staging Environment | An environment used to validate a release under conditions resembling production. |
| Production Environment | The live environment serving actual users or business operations. |
| Infrastructure as Code (IaC) | Managing infrastructure through version-controlled configuration files or code. |
| Containerization | Packaging an application and its dependencies into a container image. |
| Container Image | A packaged filesystem and metadata used to create containers. |
| Container | An isolated process environment created from a container image. |
| Orchestration | Automated management of deployed workloads, including scheduling, scaling, and recovery. |
| Kubernetes | A container orchestration platform for managing containerized workloads and services. |
| Observability | The ability to understand a system's internal state from its external outputs, especially logs, metrics, and traces. |
| Logging | Recording events and diagnostic information generated by an application or system. |
| Monitoring | Collecting and evaluating system or application data to detect issues and assess health. |
| Metrics | Numeric measurements describing system behavior over time. |
| Distributed Tracing | Tracking a request or operation across multiple services and components. |
| Uptime | The amount or proportion of time a service remains available. |
| SLA | Service Level Agreement, a formal agreement defining expected service levels and responsibilities. |
| SLO | Service Level Objective, a measurable target for a service-level indicator. |
| SLI | Service Level Indicator, a metric used to measure a service's reliability or performance. |

# 🗁 Common Web Development Abbreviations

| Abbreviation | Full Form | Description |
|---|---|---|
| WWW | World Wide Web | Interconnected web resources accessed through the Internet. |
| URL | Uniform Resource Locator | Address identifying how and where a resource can be accessed. |
| URI | Uniform Resource Identifier | Identifier for a resource. |
| URN | Uniform Resource Name | Name-based resource identifier. |
| HTTP | HyperText Transfer Protocol | Protocol for web communication. |
| HTTPS | HyperText Transfer Protocol Secure | HTTP secured with TLS. |
| HTML | HyperText Markup Language | Language for structuring web documents. |
| CSS | Cascading Style Sheets | Language for styling web documents. |
| JS | JavaScript | Programming language used across the web platform. |
| TS | TypeScript | Statically typed language that compiles to JavaScript. |
| DOM | Document Object Model | Programming representation of a document. |
| BOM | Browser Object Model | Informal term for browser-level APIs. |
| API | Application Programming Interface | Interface for software communication. |
| REST | Representational State Transfer | Architectural style for distributed systems. |
| RPC | Remote Procedure Call | Mechanism for invoking operations remotely. |
| SOAP | Simple Object Access Protocol | XML-based messaging protocol. |
| JSON | JavaScript Object Notation | Text-based data interchange format. |
| XML | Extensible Markup Language | Markup and data representation format. |
| AJAX | Asynchronous JavaScript and XML | Technique for asynchronous web communication. |
| SPA | Single-Page Application | Application with client-side navigation and rendering. |
| MPA | Multi-Page Application | Application based on separate page documents. |
| PWA | Progressive Web App | Web application with enhanced platform capabilities. |
| SSR | Server-Side Rendering | Rendering HTML on the server. |
| CSR | Client-Side Rendering | Rendering application content in the browser. |
| SSG | Static Site Generation | Generating pages during a build. |
| ISR | Incremental Static Regeneration | Regenerating static pages incrementally in supported frameworks. |
| SEO | Search Engine Optimization | Improving organic search visibility. |
| SERP | Search Engine Results Page | Page displaying search results. |
| CDN | Content Delivery Network | Distributed content delivery infrastructure. |
| DNS | Domain Name System | Domain and hostname resolution system. |
| TLS | Transport Layer Security | Cryptographic communication protocol. |
| SSL | Secure Sockets Layer | Obsolete predecessor to TLS. |
| TCP | Transmission Control Protocol | Reliable, connection-oriented transport protocol. |
| UDP | User Datagram Protocol | Connectionless transport protocol. |
| QUIC | Quick UDP Internet Connections | Secure transport protocol used by HTTP/3. |
| CORS | Cross-Origin Resource Sharing | Mechanism controlling cross-origin browser access. |
| CSP | Content Security Policy | Browser policy for restricting content sources and execution. |
| XSS | Cross-Site Scripting | Vulnerability involving unintended script execution. |
| CSRF | Cross-Site Request Forgery | Attack that abuses authenticated browser requests. |
| SSRF | Server-Side Request Forgery | Attack that causes unintended server-side requests. |
| JWT | JSON Web Token | Compact token format for claims. |
| OAuth | Open Authorization | Authorization framework for delegated access. |
| OIDC | OpenID Connect | Identity layer built on OAuth 2.0. |
| WAF | Web Application Firewall | Security filter for web traffic. |
| HSTS | HTTP Strict Transport Security | Policy enforcing HTTPS for supported browser connections. |
| SRI | Subresource Integrity | Browser verification of fetched resources using cryptographic hashes. |
| TTFB | Time to First Byte | Time until the first response byte arrives. |
| FCP | First Contentful Paint | Time until first content is rendered. |
| LCP | Largest Contentful Paint | Time until the largest qualifying content is rendered. |
| FID | First Input Delay | Historical first-interaction responsiveness metric. |
| INP | Interaction to Next Paint | Metric measuring interaction responsiveness. |
| CLS | Cumulative Layout Shift | Metric measuring unexpected layout movement. |
| API Gateway | Application Programming Interface Gateway | Entry point for API requests. |
| BFF | Backend for Frontend | Backend tailored to a specific frontend. |
| CI | Continuous Integration | Frequent integration and automated validation of changes. |
| CD | Continuous Delivery or Continuous Deployment | Automated software release or deployment practice. |
| IDE | Integrated Development Environment | Integrated software development workspace. |
| CLI | Command-Line Interface | Text-based command interface. |
| ORM | Object-Relational Mapping | Mapping between application objects and relational databases. |
| CRUD | Create, Read, Update, Delete | Common data management operations. |
| HMR | Hot Module Replacement | Updating modules during development without a full reload. |
| DOM API | Document Object Model Application Programming Interface | Browser interface for working with document nodes. |
| WCAG | Web Content Accessibility Guidelines | Accessibility recommendations for web content. |
| ARIA | Accessible Rich Internet Applications | Accessibility attributes and semantics for web interfaces. |
| FaaS | Function as a Service | Serverless execution model based on functions. |
| VPS | Virtual Private Server | Virtualized server environment. |
| SLI | Service Level Indicator | Measurement of service behavior. |
| SLO | Service Level Objective | Target for a service indicator. |
| SLA | Service Level Agreement | Formal service-level agreement. |
| IaC | Infrastructure as Code | Managing infrastructure through code or configuration. |
| WebRTC | Web Real-Time Communication | Browser technologies for real-time communication. |
| SSE | Server-Sent Events | Server-to-client event streaming over HTTP. |
| WS | WebSocket | Protocol for bidirectional communication. |
| GUI | Graphical User Interface | Interface based on visual controls. |
| UX | User Experience | Overall experience of using a product. |
| UI | User Interface | Interface through which users interact with software. |

# 🗁 Important Distinctions

| Concepts | Key Difference |
|---|---|
| Internet vs. World Wide Web | The Internet is the global network infrastructure; the Web is a system of resources and services that operates over it. |
| Website vs. Web Application | A website may primarily present information, while a web application typically provides interactive functionality. The distinction is not absolute. |
| HTTP vs. HTTPS | HTTPS is HTTP protected by TLS. |
| HTTP vs. WebSocket | HTTP uses request-response exchanges; WebSocket provides a persistent, bidirectional communication channel. |
| URI vs. URL | A URI identifies a resource; a URL is a URI that specifies a means of locating or accessing it. |
| HTML vs. CSS | HTML defines document structure and meaning; CSS controls presentation and layout. |
| JavaScript vs. TypeScript | JavaScript is the runtime language; TypeScript adds static type analysis and is generally compiled to JavaScript. |
| DOM vs. HTML | HTML is a markup language; the DOM is the browser's object representation of a parsed document. |
| DOM vs. Virtual DOM | The DOM is a browser document API; a Virtual DOM is an in-memory representation used by some UI libraries. |
| Frontend vs. Backend | Frontend handles user-facing interaction; backend handles server-side application logic and data operations. |
| Authentication vs. Authorization | Authentication verifies identity; authorization determines permitted actions. |
| Cookie vs. Session | A cookie is browser-stored data; a session is application state associated with a user's interaction. A session identifier may be stored in a cookie. |
| Local Storage vs. Session Storage | Local storage persists across browser sessions; session storage is scoped to a page session and browsing context. |
| REST vs. GraphQL | REST commonly exposes resources through HTTP endpoints; GraphQL exposes a typed schema that clients query for specific data. |
| REST vs. SOAP | REST is an architectural style; SOAP is a messaging protocol with formal message structures. |
| SSR vs. CSR | SSR generates HTML on the server; CSR generates or updates the interface primarily in the browser. |
| SSR vs. SSG | SSR generates HTML in response to requests; SSG generates pages during the build process. |
| SPA vs. MPA | SPAs primarily navigate through client-side application code; MPAs commonly load separate HTML documents for navigation. |
| Responsive vs. Adaptive Design | Responsive layouts fluidly adjust to available space; adaptive approaches may use predefined layouts or configurations for selected conditions. |
| Flexbox vs. Grid | Flexbox is primarily one-dimensional; Grid is two-dimensional. |
| Margin vs. Padding | Margin creates space outside the border; padding creates space inside the border. |
| GET vs. POST | GET retrieves a representation and is defined as safe; POST submits content for resource-specific processing. |
| PUT vs. PATCH | PUT generally replaces a target resource representation; PATCH applies partial modifications. |
| 301 vs. 302 | 301 indicates a permanent redirect; 302 indicates a temporary redirect. |
| 307 vs. 308 | Both preserve the request method and content; 307 is temporary and 308 is permanent. |
| CDN vs. Reverse Proxy | A CDN distributes content through geographically distributed edge infrastructure; a reverse proxy forwards requests to backend services and may also cache content. |
| Minification vs. Compression | Minification removes unnecessary source characters; compression encodes data to reduce transmission or storage size. |
| Debouncing vs. Throttling | Debouncing waits for repeated events to stop; throttling limits execution frequency during repeated events. |
| Unit Testing vs. Integration Testing | Unit tests verify isolated units; integration tests verify interactions among components. |
| CI vs. CD | CI validates integrated changes; CD automates release preparation or deployment, depending on the practice. |
| Horizontal vs. Vertical Scaling | Horizontal scaling adds instances; vertical scaling increases resources on an existing instance. |
| Web Server vs. Application Server | A web server primarily handles web protocol traffic and static content; an application server executes application logic. Modern servers may perform both roles. |
| DNS vs. Hosting | DNS resolves domain names; hosting provides the infrastructure that serves application resources. |
| CDN vs. DNS | DNS resolves names to records; a CDN delivers content through distributed infrastructure. |
| CORS vs. Same-Origin Policy | The Same-Origin Policy restricts certain cross-origin access; CORS provides a controlled mechanism for servers to allow it. |
| Cache vs. Database | A cache stores data for faster access; a database provides persistent data management and querying. |
| Web Component vs. Framework Component | Web Components use browser standards; framework components rely on the conventions and runtime of a particular framework. |

# 🗁 Practical Web Development Reference

| Task | Relevant Technologies or Concepts |
|---|---|
| Build a page structure | HTML, semantic elements, accessibility |
| Style a page | CSS, Flexbox, Grid, responsive design |
| Add browser interactions | JavaScript, DOM, browser events |
| Build a typed frontend | TypeScript, component architecture |
| Fetch server data | Fetch API, HTTP, JSON |
| Build a REST API | HTTP methods, routes, controllers, validation |
| Design a GraphQL API | Schema, queries, mutations, resolvers |
| Secure an application | HTTPS, authentication, authorization, CSP, input validation |
| Improve loading performance | Image optimization, caching, code splitting, lazy loading |
| Improve interaction responsiveness | Main-thread optimization, INP, event handling |
| Improve visual stability | Layout sizing, font loading, CLS monitoring |
| Support mobile devices | Responsive design, viewport configuration, touch-friendly controls |
| Improve search visibility | SEO, metadata, structured data, sitemap |
| Make content accessible | Semantic HTML, ARIA where necessary, keyboard support, WCAG |
| Automate browser testing | Playwright, Cypress, Selenium |
| Debug network requests | Browser DevTools, HTTP headers, request waterfall |
| Deploy a web application | Build tools, hosting, reverse proxy, DNS, TLS |
| Distribute static assets | CDN, cache headers, compression |
| Build offline functionality | Service workers, Cache API, IndexedDB |
| Support real-time updates | WebSocket, SSE, WebRTC |
| Monitor production behavior | Logs, metrics, traces, uptime monitoring |

# 🗁 Further Learning Resources

* [MDN Web Docs](https://developer.mozilla.org/) — Comprehensive documentation for HTML, CSS, JavaScript, and browser APIs.
* [WHATWG HTML Living Standard](https://html.spec.whatwg.org/) — The current HTML standard.
* [W3C](https://www.w3.org/) — Web standards and accessibility specifications.
* [ECMAScript Specification](https://tc39.es/ecma262/) — The formal JavaScript language specification.
* [CSS Specifications](https://www.w3.org/Style/CSS/) — CSS standards and specifications.
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — HTTP methods, status codes, and semantics.
* [HTTP/1.1 — RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) — HTTP/1.1 message syntax and routing.
* [HTTP/2 — RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) — HTTP/2 protocol specification.
* [HTTP/3 — RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) — HTTP/3 protocol specification.
* [MDN HTTP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP) — Practical HTTP documentation.
* [OWASP](https://owasp.org/) — Web application security guidance and resources.
* [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Awareness document covering major web application security risks.
* [web.dev](https://web.dev/) — Guidance on web performance, accessibility, and modern web development.
* [Google Search Central](https://developers.google.com/search/docs) — Official search engine optimization documentation.
* [Can I Use](https://caniuse.com/) — Browser compatibility information for web technologies.
* [OpenAPI Initiative](https://www.openapis.org/) — OpenAPI specification and ecosystem.
* [GraphQL Documentation](https://graphql.org/learn/) — Official GraphQL learning resources.
* [Web.dev Learn](https://web.dev/learn/) — Structured learning material for modern web technologies.
