# PDF Processing

PDF (Portable Document Format) is a widely used document format for sharing, storing, and presenting information consistently across different devices and operating systems.

Backend applications frequently process PDF files for:

* Generating invoices and receipts.
* Creating reports and certificates.
* Exporting application data.
* Generating contracts and agreements.
* Uploading and downloading documents.
* Extracting text and metadata.
* Merging and splitting documents.
* Adding watermarks and page numbers.
* Protecting documents with passwords.
* Generating document previews.

PDF processing is an important backend capability because many business applications need to generate, manipulate, and distribute documents automatically.

# 🗁 Understanding PDF Files

A PDF document can contain several types of content:

* Text.
* Images.
* Vector graphics.
* Fonts.
* Links and annotations.
* Forms and interactive fields.
* Metadata.
* Embedded files.
* Digital signatures.

A PDF preserves document layout, allowing its content to appear consistently across different platforms when the necessary rendering resources are available.

Unlike a simple text file, a PDF has an internal structure containing objects, references, streams, and document metadata.

This makes PDF generation and manipulation more complex than writing plain text into a file.

# 🗁 PDF Processing Workflow

A typical backend PDF workflow looks like this:

```text
Client
  |
  | Upload / Request PDF
  v
Backend API
  |
  |-- Authentication
  |-- Authorization
  |-- Validation
  |
  v
PDF Processing
  |
  |-- Generate
  |-- Extract Text
  |-- Merge
  |-- Split
  |-- Compress
  |-- Add Watermark
  |
  v
Storage
  |
  v
Database
  |
  |-- Document ID
  |-- Filename
  |-- Storage Key
  |-- Page Count
  |-- File Size
  |-- Processing Status
  |
  v
Client
```

For expensive operations, PDF processing can be moved to background workers.

# 🗁 PDF Libraries for Node.js

Several libraries are available for PDF generation and manipulation.

| Library | Main purpose |
| --- | --- |
| PDFKit | Programmatic PDF generation |
| pdf-lib | Creating and modifying PDF documents |
| Puppeteer | Generating PDFs from HTML and CSS |
| Playwright | Browser-based PDF generation |
| pdfjs-dist | Reading and rendering PDF documents |
| pdf-parse | Extracting text from PDFs |
| pdf2pic | Converting PDF pages into images |

Different libraries solve different problems.

For example:

* PDFKit is useful for drawing and generating documents programmatically.
* pdf-lib is useful for manipulating existing PDF documents.
* Puppeteer is useful for converting HTML pages into PDFs.
* PDF.js is useful for rendering and reading PDF content.

# 🗁 Generating PDFs with PDFKit

PDFKit is a Node.js library for creating PDF documents programmatically.

Install it:

```bash
npm install pdfkit
```

Create a basic PDF:

```javascript
import PDFDocument from "pdfkit";
import fs from "node:fs";

const doc = new PDFDocument();

const output = fs.createWriteStream(
  "report.pdf"
);

doc.pipe(output);

doc
  .fontSize(24)
  .text("Monthly Report", {
    align: "center",
  });

doc.moveDown();

doc
  .fontSize(12)
  .text("This is a sample PDF document.");

doc.end();
```

The `PDFDocument` instance represents the document being generated.

The `pipe()` method sends the generated PDF data to a writable stream.

The `end()` method signals that document generation is complete.

# 🗁 Adding Text and Formatting

PDFKit provides methods for positioning and formatting text.

Example:

```javascript
import PDFDocument from "pdfkit";
import fs from "node:fs";

const doc = new PDFDocument();

doc.pipe(
  fs.createWriteStream("formatted.pdf")
);

doc
  .fontSize(28)
  .font("Helvetica-Bold")
  .text("Invoice", {
    align: "center",
  });

doc.moveDown();

doc
  .fontSize(12)
  .font("Helvetica")
  .text("Invoice Number: INV-1001");

doc.text("Customer: John Doe");

doc.text("Amount: $250.00");

doc.end();
```

Common formatting operations include:

* Font selection.
* Font size.
* Text alignment.
* Text color.
* Line spacing.
* Text positioning.
* Paragraph wrapping.

For non-Latin text, register and use a font that supports the required character set. Standard PDF fonts may not contain all Unicode characters.

# 🗁 Adding Images to PDFs

PDFKit supports embedding images into generated documents.

```javascript
import PDFDocument from "pdfkit";
import fs from "node:fs";

const doc = new PDFDocument();

doc.pipe(
  fs.createWriteStream("image-report.pdf")
);

doc
  .fontSize(22)
  .text("Product Report");

doc.moveDown();

doc.image("uploads/product.jpg", {
  fit: [300, 200],
  align: "center",
});

doc.end();
```

Images are useful for:

* Company logos.
* Product photographs.
* Charts.
* Signatures.
* Report illustrations.

Image dimensions and placement should be controlled to avoid overflowing page boundaries.

# 🗁 Creating Multi-Page PDFs

PDFKit can generate multiple pages.

```javascript
import PDFDocument from "pdfkit";
import fs from "node:fs";

const doc = new PDFDocument({
  size: "A4",
  margin: 50,
});

doc.pipe(
  fs.createWriteStream("multi-page.pdf")
);

doc
  .fontSize(24)
  .text("Page One");

doc.addPage();

doc
  .fontSize(24)
  .text("Page Two");

doc.addPage();

doc
  .fontSize(24)
  .text("Page Three");

doc.end();
```

Common page sizes include:

* A4.
* A3.
* A5.
* Letter.
* Legal.

Page layout should account for margins, content overflow, headers, and footers.

# 🗁 Generating PDFs from HTML

Many applications already generate invoices, reports, and documents using HTML and CSS.

Instead of manually positioning every text element, a browser engine can render HTML and convert it into a PDF.

Puppeteer is commonly used for this purpose.

Install it:

```bash
npm install puppeteer
```

Example:

```javascript
import puppeteer from "puppeteer";

const browser = await puppeteer.launch();

try {
  const page = await browser.newPage();

  await page.setContent(`
    <!DOCTYPE html>
    <html>
      <head>
        <style>
          body {
            font-family: Arial, sans-serif;
            padding: 40px;
          }

          h1 {
            color: #2563eb;
            text-align: center;
          }
        </style>
      </head>

      <body>
        <h1>Monthly Report</h1>
        <p>This PDF was generated from HTML.</p>
      </body>
    </html>
  `, {
    waitUntil: "networkidle0",
  });

  await page.pdf({
    path: "report.pdf",
    format: "A4",
    printBackground: true,
  });
} finally {
  await browser.close();
}
```

Puppeteer launches a browser, renders the HTML, and uses the browser's PDF generation capabilities.

Advantages:

* Reuses frontend HTML and CSS.
* Supports complex layouts.
* Supports tables and charts.
* Makes document styling easier.
* Supports print-specific CSS.

Disadvantages:

* Requires browser infrastructure.
* Consumes more resources than simple PDF generation.
* Needs careful handling of fonts and external resources.
* Browser processes should be managed efficiently.

For high-volume systems, reuse browser instances or manage a controlled browser pool rather than launching unlimited browsers for individual requests.

# 🗁 Print-Specific CSS

HTML documents can use CSS specifically for PDF and print layouts.

Example:

```css
@page {
  size: A4;
  margin: 20mm;
}

@media print {
  body {
    font-size: 12px;
  }

  .no-print {
    display: none;
  }

  .page-break {
    break-before: page;
  }
}
```

Useful CSS properties include:

* `@page`.
* `break-before`.
* `break-after`.
* `break-inside`.
* `page-break-before` (legacy).
* `page-break-after` (legacy).

These properties help control page dimensions and content placement.

For example, `break-inside: avoid` can help prevent a table row or card from being split across pages, although actual behavior depends on the browser's print layout engine.

# 🗁 Creating PDFs with pdf-lib

`pdf-lib` can create new PDF files and modify existing documents.

Install it:

```bash
npm install pdf-lib
```

Create a basic PDF:

```javascript
import {
  PDFDocument,
  StandardFonts,
  rgb,
} from "pdf-lib";

import fs from "node:fs/promises";

const pdfDoc = await PDFDocument.create();

const page = pdfDoc.addPage();

const font = await pdfDoc.embedFont(
  StandardFonts.Helvetica
);

page.drawText("Hello PDF!", {
  x: 50,
  y: 750,
  size: 24,
  font,
  color: rgb(0, 0, 0),
});

const pdfBytes = await pdfDoc.save();

await fs.writeFile(
  "document.pdf",
  pdfBytes
);
```

This approach is useful when documents need to be created or modified through programmatic drawing operations.

# 🗁 Reading Existing PDFs

Applications may need to read uploaded PDF documents and extract information.

Examples include:

* Extracting invoice numbers.
* Reading document contents.
* Searching document text.
* Processing uploaded reports.
* Building document indexing systems.

One option is `pdfjs-dist`, the JavaScript distribution of PDF.js.

Install it:

```bash
npm install pdfjs-dist
```

A simplified example of extracting text:

```javascript
import fs from "node:fs/promises";

import {
  getDocument,
} from "pdfjs-dist/legacy/build/pdf.mjs";

const data = new Uint8Array(
  await fs.readFile("report.pdf")
);

const pdf = await getDocument({
  data,
}).promise;

let extractedText = "";

for (
  let pageNumber = 1;
  pageNumber <= pdf.numPages;
  pageNumber++
) {
  const page = await pdf.getPage(pageNumber);

  const content = await page.getTextContent();

  const pageText = content.items
    .map((item) => item.str)
    .join(" ");

  extractedText += pageText + "\n";
}

console.log(extractedText);
```

The example extracts text from each page.

PDF text extraction does not necessarily preserve the original visual layout, table structure, or reading order.

Scanned PDFs may contain only page images rather than selectable text. Those documents generally require Optical Character Recognition (OCR).

# 🗁 Optical Character Recognition (OCR)

OCR converts text inside images into machine-readable text.

For example, a scanned invoice may contain an image of printed text rather than actual PDF text objects.

An OCR pipeline may look like this:

```text
Scanned PDF
    |
    v
Render PDF Pages
    |
    v
Image Processing
    |
    v
OCR Engine
    |
    v
Extracted Text
    |
    v
Data Validation
    |
    v
Database
```

Common OCR technologies include:

* Tesseract.
* Google Cloud Vision.
* Amazon Textract.
* Azure AI Document Intelligence.

OCR is useful for:

* Scanned invoices.
* Receipts.
* Identity documents.
* Printed forms.
* Historical documents.
* Document search systems.

OCR results are not always accurate. Applications should validate extracted values, especially when processing financial or legal documents.

# 🗁 Merging PDF Documents

Merging combines multiple PDF files into one document.

This is useful for:

* Combining invoices.
* Creating consolidated reports.
* Joining document attachments.
* Combining multiple user-submitted documents.

Using `pdf-lib`:

```javascript
import {
  PDFDocument,
} from "pdf-lib";

import fs from "node:fs/promises";

async function mergePDFs(files) {
  const mergedPdf = await PDFDocument.create();

  for (const file of files) {
    const bytes = await fs.readFile(file);

    const pdf = await PDFDocument.load(bytes);

    const pages = await mergedPdf.copyPages(
      pdf,
      pdf.getPageIndices()
    );

    for (const page of pages) {
      mergedPdf.addPage(page);
    }
  }

  return mergedPdf.save();
}

const result = await mergePDFs([
  "invoice.pdf",
  "terms.pdf",
  "attachment.pdf",
]);

await fs.writeFile("combined.pdf", result);
```

The `copyPages()` method copies pages from one document into another.

The final document contains the selected pages from all source documents.

# 🗁 Splitting PDF Documents

Splitting divides one PDF into multiple smaller documents.

For example, a 20-page PDF can be separated into individual page groups.

```javascript
import {
  PDFDocument,
} from "pdf-lib";

import fs from "node:fs/promises";

const bytes = await fs.readFile("report.pdf");

const sourcePdf = await PDFDocument.load(bytes);

const pageCount = sourcePdf.getPageCount();

for (let i = 0; i < pageCount; i++) {
  const newPdf = await PDFDocument.create();

  const [page] = await newPdf.copyPages(
    sourcePdf,
    [i]
  );

  newPdf.addPage(page);

  const output = await newPdf.save();

  await fs.writeFile(
    `page-${i + 1}.pdf`,
    output
  );
}
```

This example creates one PDF per page.

For large documents, splitting should be processed with appropriate concurrency and memory limits.

# 🗁 Adding Watermarks

A watermark is text or an image placed over a document to identify or protect its contents.

Common examples:

* CONFIDENTIAL.
* DRAFT.
* SAMPLE.
* COMPANY NAME.
* COPYRIGHT NOTICE.

Using `pdf-lib`:

```javascript
import {
  PDFDocument,
  StandardFonts,
  rgb,
  degrees,
} from "pdf-lib";

import fs from "node:fs/promises";

const bytes = await fs.readFile("report.pdf");

const pdfDoc = await PDFDocument.load(bytes);

const font = await pdfDoc.embedFont(
  StandardFonts.HelveticaBold
);

const pages = pdfDoc.getPages();

for (const page of pages) {
  const { width, height } = page.getSize();

  page.drawText("CONFIDENTIAL", {
    x: width / 4,
    y: height / 2,
    size: 40,
    font,
    color: rgb(0.7, 0.7, 0.7),
    opacity: 0.3,
    rotate: degrees(45),
  });
}

const output = await pdfDoc.save();

await fs.writeFile(
  "watermarked.pdf",
  output
);
```

Watermarks are useful for visual identification but should not be treated as a strong security mechanism. They do not prevent someone from copying or redistributing the document.

# 🗁 Protecting PDF Documents

Some PDF libraries support encryption and password protection.

PDF protection can involve:

* Passwords required to open documents.
* Permission restrictions.
* Encryption.
* Digital signatures.

These features serve different purposes.

A password-protected PDF may restrict opening a document, while permission settings may restrict certain operations in compatible readers.

However, PDF permission restrictions should not be treated as a replacement for server-side access control.

For sensitive documents, protect the original file in private storage and authorize every download.

Use well-maintained libraries and verify the encryption algorithms and security properties they actually support.

# 🗁 PDF Metadata

PDF documents can contain metadata such as:

* Title.
* Author.
* Subject.
* Keywords.
* Creation date.
* Modification date.
* Producer.
* Creator.

With `pdf-lib`:

```javascript
import {
  PDFDocument,
} from "pdf-lib";

const pdfDoc = await PDFDocument.create();

pdfDoc.setTitle("Monthly Report");

pdfDoc.setAuthor("Example Company");

pdfDoc.setSubject("Business Performance");

pdfDoc.setKeywords([
  "report",
  "business",
  "monthly",
]);

pdfDoc.setCreator("Backend Application");

pdfDoc.setProducer("PDF Processing Service");
```

Metadata improves document identification and organization.

Avoid inserting confidential or personal information into metadata unless required.

# 🗁 PDF Compression and Optimization

PDF optimization attempts to reduce document size and improve delivery performance.

Possible techniques include:

* Compressing embedded images.
* Resizing unnecessarily large images.
* Using appropriate image formats.
* Removing unused objects where supported.
* Avoiding unnecessary embedded resources.
* Subsetting fonts where supported.
* Applying suitable PDF stream compression.

PDF optimization is not identical to ZIP compression.

A PDF may contain already-compressed images and other binary resources that cannot be reduced significantly through additional compression.

Always compare output quality and file size before choosing an optimization strategy.

# 🗁 Uploading and Validating PDFs

Uploaded PDFs should be validated before processing.

Important checks include:

* Maximum file size.
* Allowed file format.
* File signature.
* Successful PDF parsing.
* Maximum page count.
* Resource consumption.
* Access permissions.
* Malware scanning when appropriate.

A filename ending in `.pdf` does not prove that the file is a valid PDF.

The PDF signature commonly begins with:

```text
%PDF-
```

However, checking the signature alone does not guarantee that the document is structurally valid or safe to process.

PDF parsing and rendering should be treated as operations on untrusted input.

# 🗁 PDF Processing with Background Jobs

Some PDF operations are computationally expensive.

Examples include:

* OCR.
* Rendering hundreds of pages.
* Generating reports.
* Merging large documents.
* Processing embedded images.
* Extracting text from large collections.

A background-processing architecture can improve API responsiveness.

```text
Client
  |
  v
Upload PDF
  |
  v
Backend API
  |
  v
Store Original
  |
  v
Create Processing Job
  |
  v
Background Worker
  |
  |-- Validate
  |-- Extract Text
  |-- Generate Preview
  |-- Apply Watermark
  |
  v
Store Result
  |
  v
Update Status
  |
  v
Client Retrieves Result
```

Possible processing statuses:

* `pending`
* `processing`
* `completed`
* `failed`

Jobs should be retryable and idempotent. Temporary processing files should be cleaned up after successful or failed execution.

# 🗁 PDF Processing API Design

A backend may expose several endpoints for PDF operations.

Example API:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/documents` | Upload a PDF |
| `GET` | `/api/documents/:id` | Retrieve document metadata |
| `GET` | `/api/documents/:id/download` | Download a PDF |
| `POST` | `/api/documents/merge` | Merge multiple PDFs |
| `POST` | `/api/documents/:id/split` | Split a PDF |
| `POST` | `/api/documents/:id/extract-text` | Extract document text |
| `GET` | `/api/documents/:id/status` | Check processing status |
| `DELETE` | `/api/documents/:id` | Delete a document |

Example upload response:

```json
{
  "data": {
    "id": "document_123",
    "filename": "report.pdf",
    "mimeType": "application/pdf",
    "size": 524288,
    "status": "pending"
  }
}
```

Example completed processing response:

```json
{
  "data": {
    "id": "document_123",
    "status": "completed",
    "pageCount": 12,
    "downloadUrl": "/api/documents/document_123/download"
  }
}
```

The download URL should point to an authorized endpoint or another appropriately protected delivery mechanism.

# 🗁 PDF Processing Security

PDF documents can contain complex structures and active content.

Important security considerations include:

**Validate uploaded documents**

Verify that the file can be parsed as a PDF rather than trusting its extension.

**Limit processing resources**

Set appropriate file-size, page-count, memory, CPU, and processing-time limits.

**Protect against malicious content**

Scan documents where appropriate and isolate processing workloads.

**Control external resource access**

When generating PDFs from HTML, restrict access to untrusted external URLs and local resources. Otherwise, a malicious document template or input could cause unintended network requests or expose internal resources.

**Use private storage**

Keep confidential documents inaccessible through unrestricted public URLs.

**Enforce authorization**

Check user permissions before reading, modifying, or downloading documents.

**Handle temporary files**

Remove intermediate files and failed processing artifacts.

**Keep dependencies updated**

PDF parsers, renderers, and document-processing tools should be maintained and patched.

# 🗁 Common PDF Processing Problems

| Problem | Possible cause | Solution |
| --- | --- | --- |
| PDF generation fails | Invalid content or incorrect library usage | Review generation logic |
| PDF layout is incorrect | Incorrect page dimensions or styling | Review layout and print CSS |
| Fonts appear incorrectly | Missing font support | Embed a compatible font |
| Text extraction returns nothing | Scanned image-only PDF | Use OCR |
| Merged PDF is corrupted | Invalid source document | Validate source PDFs |
| Generated PDF is too large | Large embedded images | Optimize image resources |
| PDF processing consumes too much memory | Large documents or excessive concurrency | Use background workers and resource limits |
| Special characters appear incorrectly | Missing font glyphs or encoding issues | Use appropriate embedded fonts |
| HTML-generated PDF differs from browser display | Print layout or rendering differences | Test print CSS and browser configuration |
| Processing takes too long | Complex rendering or OCR | Optimize workloads and control concurrency |
| Temporary files accumulate | Missing cleanup logic | Implement cleanup and retention policies |

# 🗁 Best Practices

* Choose a PDF library according to the required operation.
* Use PDFKit for programmatic document generation.
* Use Puppeteer for HTML-to-PDF generation.
* Use pdf-lib for document creation and manipulation.
* Use PDF.js for reading and rendering PDF content.
* Use OCR for scanned documents.
* Validate uploaded PDFs before processing.
* Limit file size, page count, and processing resources.
* Embed appropriate fonts for consistent rendering.
* Keep confidential PDFs in private storage.
* Enforce authorization for every document operation.
* Move expensive processing into background workers.
* Clean up temporary files.
* Handle malformed documents and processing failures.
* Monitor processing time, output size, and failure rates.
* Test generated PDFs across relevant PDF viewers.

# 🗁 Practical Exercises

* Generate a basic PDF using PDFKit.
* Create an invoice with formatted text and a company logo.
* Generate a multi-page report.
* Convert an HTML invoice into a PDF using Puppeteer.
* Add print-specific CSS for page layouts.
* Create a PDF using pdf-lib.
* Extract text from an existing PDF using PDF.js.
* Build an OCR workflow for scanned documents.
* Merge multiple PDF files.
* Split a PDF into individual pages.
* Add a CONFIDENTIAL watermark.
* Read and update PDF metadata.
* Build an Express API that accepts PDF uploads.
* Move PDF processing into a background worker.
* Store generated PDFs in object storage.
* Implement authorized PDF downloads.

# 🗁 Key Takeaways

* PDF processing is used to generate, read, manipulate, and deliver documents.
* PDFKit is useful for programmatic PDF generation.
* Puppeteer converts HTML and CSS into PDF documents.
* pdf-lib supports PDF creation and manipulation.
* PDF.js can read and render PDF documents.
* OCR extracts text from scanned image-based documents.
* PDF processing can involve merging, splitting, watermarking, and metadata management.
* Uploaded PDFs must be validated and processed as untrusted input.
* Background workers are useful for expensive document operations.
* Private document storage and authorization are essential for secure applications.

# 🗁 Further Reading

* PDFKit — Documentation: <https://pdfkit.org/>
* pdf-lib — Documentation: <https://pdf-lib.js.org/>
* Puppeteer — PDF Generation: <https://pptr.dev/guides/pdf-generation>
* PDF.js — Documentation: <https://mozilla.github.io/pdf.js/>
* Tesseract OCR: <https://github.com/tesseract-ocr/tesseract>
* MDN — PDF Files: <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types>
* OWASP — File Upload Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html>
