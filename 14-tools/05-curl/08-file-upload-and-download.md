# cURL File Upload and Download

cURL supports transferring files between a local system and remote servers using HTTP, HTTPS, FTP, SFTP, and other supported protocols.

File transfer is an essential part of API integration, automation, deployment workflows, and system administration.

Common file-transfer operations include:

* Downloading files from URLs.
* Uploading files to HTTP endpoints.
* Uploading files using multipart form data.
* Transferring binary files.
* Downloading files with their original filenames.
* Resuming interrupted downloads.
* Uploading files using HTTP PUT.
* Saving response headers and metadata.
* Automating bulk downloads and uploads.

This document focuses on practical file-transfer operations using cURL.

# 🗁 Understanding File Transfer

File transfers generally involve two operations:

**Download**

The client receives a file from a remote server and saves it locally.

**Upload**

The client sends a local file to a remote server.

```mermaid
flowchart TD
    A["Start file transfer"] --> B{"Transfer direction?"}
    B -->|"Download"| C["Request remote resource"]
    C --> D["Receive response data"]
    D --> E["Save file locally"]
    B -->|"Upload"| F["Read local file"]
    F --> G["Send file to server"]
    G --> H["Server processes file"]
    H --> I["Receive upload response"]
```

# 🗁 Basic File Download

The simplest way to download a file is to use `curl` with a URL.

```bash
curl https://example.com/document.pdf
```

By default, cURL writes the response body to standard output.

For binary files, this is usually not the desired behavior. Use `-o` to save the response to a file.

```bash
curl -o document.pdf \
  https://example.com/document.pdf
```

The downloaded content is saved as `document.pdf`.

# 🗁 Saving Files with `-o`

The `-o` or `--output` option specifies the local output filename.

```bash
curl -o image.png \
  https://example.com/images/photo.png
```

You can specify an absolute path:

```bash
curl -o /home/user/Downloads/report.pdf \
  https://example.com/report.pdf
```

You can also use a relative path:

```bash
curl -o ./downloads/report.pdf \
  https://example.com/report.pdf
```

The destination directory must already exist.

Example:

```bash
mkdir -p downloads

curl -o downloads/report.pdf \
  https://example.com/report.pdf
```

# 🗁 Downloading with the Original Filename

Use `-O` or `--remote-name` to save the file using the final component of the URL path.

```bash
curl -O https://example.com/files/document.pdf
```

The file is saved as:

```text
document.pdf
```

Another example:

```bash
curl -O https://example.com/images/logo.png
```

The output filename is:

```text
logo.png
```

Unlike `-o`, `-O` does not require you to specify the filename.

# 🗁 Difference Between `-o` and `-O`

| Option | Behavior | Example |
|---|---|---|
| `-o filename` | Uses a filename specified by the user | `curl -o report.pdf URL` |
| `-O` | Uses the filename from the URL path | `curl -O URL` |
| `--remote-name` | Long form of `-O` | `curl --remote-name URL` |

Use `-o` when you need predictable output names.

Use `-O` when the URL already contains the desired filename.

# 🗁 Using the Server-Provided Filename

Some servers provide a filename through the `Content-Disposition` response header.

Example:

```http
Content-Disposition: attachment; filename="annual-report.pdf"
```

Use `-J` or `--remote-header-name` together with `-O`:

```bash
curl -OJ https://example.com/download?id=123
```

cURL uses the filename supplied by the server when available.

The server-provided filename is not guaranteed to be present or trustworthy. Review filenames and save downloads into a controlled directory.

# 🗁 Following Redirects During Downloads

Some download URLs redirect to another location.

Use `-L` or `--location` to follow redirects.

```bash
curl -L -o application.zip \
  https://example.com/download/application
```

Without `-L`, cURL normally returns the redirect response instead of following it.

Use the original filename from the final URL:

```bash
curl -L -O \
  https://example.com/download/application
```

Use the server-provided filename:

```bash
curl -L -OJ \
  https://example.com/download?id=123
```

Be careful when downloading from redirected URLs. Check the final destination and avoid forwarding sensitive credentials to untrusted hosts.

# 🗁 Displaying Download Progress

cURL displays a progress meter by default when connected to a terminal.

Example:

```bash
curl -o archive.zip \
  https://example.com/archive.zip
```

The progress meter typically includes:

* Percentage completed.
* Total size.
* Downloaded size.
* Average download speed.
* Time spent.
* Estimated remaining time.
* Current transfer speed.

Use `-#` or `--progress-bar` for a simpler progress display.

```bash
curl -# -O \
  https://example.com/archive.zip
```

Use `-sS` to suppress the progress meter while preserving error messages.

```bash
curl -sS -o archive.zip \
  https://example.com/archive.zip
```

# 🗁 Downloading Large Files

For large downloads, use options that provide clear error handling and progress information.

```bash
curl -fL --progress-bar \
  -o large-file.zip \
  https://example.com/large-file.zip
```

Option explanation:

| Option | Purpose |
|---|---|
| `-f` | Treat HTTP error responses as failures |
| `-L` | Follow redirects |
| `--progress-bar` | Display a progress bar |
| `-o` | Save the response to a file |

For more detailed HTTP failure handling while retaining the response body, use `--fail-with-body`.

```bash
curl --fail-with-body -L \
  -o response.zip \
  https://example.com/response.zip
```

# 🗁 Resuming Interrupted Downloads

Large downloads may fail because of network interruptions.

Use `-C -` or `--continue-at -` to resume an existing partial download when the server supports byte-range requests.

```bash
curl -C - -O \
  https://example.com/large-file.zip
```

Using an explicit output filename:

```bash
curl -C - -o large-file.zip \
  https://example.com/large-file.zip
```

cURL determines the current local file size and requests the remaining data.

The server must support the required range request behavior. If it does not, the download may fail or require restarting.

# 🗁 Understanding HTTP Range Requests

HTTP supports partial downloads through the `Range` request header.

Example:

```http
Range: bytes=1000-
```

This requests data starting at byte position `1000`.

A server supporting the request may respond with:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 1000-9999/10000
```

The `206 Partial Content` status indicates that the response contains only part of the requested resource.

A server may instead return `200 OK` when it does not support or honor the range request.

# 🗁 Downloading a Specific Byte Range

Use `-r` or `--range` to request a specific byte range.

```bash
curl -r 0-999 \
  https://example.com/large-file.bin \
  -o first-1000-bytes.bin
```

This requests bytes from position `0` through `999`.

Request a range starting at byte `1000`:

```bash
curl -r 1000-1999 \
  https://example.com/large-file.bin \
  -o next-1000-bytes.bin
```

Range support depends on the server and the requested resource.

# 🗁 Downloading Multiple Files

cURL can download multiple URLs in one command.

```bash
curl -O https://example.com/file1.zip \
     -O https://example.com/file2.zip \
     -O https://example.com/file3.zip
```

Each `-O` saves the file using its URL-derived filename.

You can also assign individual filenames:

```bash
curl \
  -o report.pdf https://example.com/report.pdf \
  -o image.png https://example.com/image.png
```

For many URLs, use a URL list.

Create `urls.txt`:

```text
https://example.com/file1.zip
https://example.com/file2.zip
https://example.com/file3.zip
```

Download them:

```bash
while IFS= read -r url; do
    curl -fL -O "$url"
done < urls.txt
```

For production automation, validate each URL and handle failures explicitly.

# 🗁 Using `--remote-name-all`

By default, `-O` applies to the URL associated with that option.

Use `--remote-name-all` to enable remote-name output for all URLs.

```bash
curl --remote-name-all \
  https://example.com/file1.zip \
  https://example.com/file2.zip \
  https://example.com/file3.zip
```

This is useful when downloading several files using URL lists or multiple URL arguments.

# 🗁 Uploading Files with HTTP PUT

HTTP PUT can upload a file directly to a server resource.

Use `-T` or `--upload-file`.

```bash
curl -T document.pdf \
  https://example.com/uploads/document.pdf
```

Equivalent long option:

```bash
curl --upload-file document.pdf \
  https://example.com/uploads/document.pdf
```

For HTTP and HTTPS, cURL normally uses the PUT method for this upload operation.

A successful response depends on the server's upload implementation and permissions.

# 🗁 Uploading with an Explicit PUT Method

You can explicitly specify the method:

```bash
curl -X PUT \
  --upload-file document.pdf \
  https://example.com/uploads/document.pdf
```

However, `-T` already selects the appropriate upload behavior for HTTP PUT, so `-X PUT` is usually unnecessary.

# 🗁 Uploading a File with Authentication

Many upload endpoints require authentication.

Bearer token example:

```bash
curl -T document.pdf \
  -H "Authorization: Bearer $API_TOKEN" \
  https://api.example.com/files/document.pdf
```

Basic Authentication example:

```bash
curl -u alice \
  -T document.pdf \
  https://api.example.com/files/document.pdf
```

The server must support the requested upload method and authentication mechanism.

# 🗁 Uploading Files with Multipart Form Data

Multipart form data is widely used by web applications and REST APIs.

Use `-F` or `--form`.

```bash
curl -X POST https://api.example.com/upload \
  -F "file=@document.pdf"
```

cURL creates the multipart request automatically.

A request may include additional form fields:

```bash
curl https://api.example.com/upload \
  -F "title=Project Documentation" \
  -F "description=Technical project files" \
  -F "file=@document.pdf"
```

You can upload multiple files:

```bash
curl https://api.example.com/upload \
  -F "document=@document.pdf" \
  -F "image=@cover.png"
```

# 🗁 Specifying the Uploaded Filename

Use the `filename` parameter to control the filename presented in the multipart request.

```bash
curl https://api.example.com/upload \
  -F "file=@document.pdf;filename=annual-report.pdf"
```

The local file remains `document.pdf`, but the server receives the supplied multipart filename.

This does not guarantee that the server will store the file using that name.

# 🗁 Specifying the File Content Type

You can specify the MIME type of a multipart file.

```bash
curl https://api.example.com/upload \
  -F "file=@document.pdf;type=application/pdf"
```

Multiple fields with different content types:

```bash
curl https://api.example.com/upload \
  -F "document=@document.pdf;type=application/pdf" \
  -F "image=@cover.png;type=image/png"
```

The server should validate actual file contents instead of trusting the client-provided MIME type.

# 🗁 Uploading a File from Standard Input

Use `-T -` to read an upload from standard input.

```bash
cat document.txt | curl -T - \
  https://example.com/uploads/document.txt
```

You can also pipe generated data:

```bash
printf "Generated report\n" | curl -T - \
  https://example.com/uploads/report.txt
```

For multipart form data, `-F` supports reading file content from standard input using `@-`:

```bash
cat document.pdf | curl \
  -F "file=@-;filename=document.pdf" \
  https://api.example.com/upload
```

The endpoint must support the corresponding upload format.

# 🗁 Uploading Binary Files

Use `-T` or multipart form data for binary uploads, depending on the server API.

Direct upload:

```bash
curl -T archive.bin \
  https://example.com/uploads/archive.bin
```

Multipart upload:

```bash
curl https://api.example.com/upload \
  -F "file=@archive.bin"
```

The two methods produce different HTTP request formats.

| Method | Request format | Typical use |
|---|---|---|
| `-T` | Direct file upload | HTTP PUT endpoints |
| `-F` | Multipart form data | Web forms and upload APIs |

# 🗁 Uploading Multiple Files with a Loop

You can automate multiple file uploads.

```bash
for file in ./uploads/*; do
    [ -f "$file" ] || continue

    curl -fS \
      -F "file=@$file" \
      https://api.example.com/upload
done
```

Option explanation:

* `-f` treats HTTP error responses as failures.
* `-S` displays error messages when used with silent mode; in this example, it has no meaningful effect without `-s`.
* `-F` creates a multipart file field.

A simpler equivalent without the unnecessary `-S` is:

```bash
for file in ./uploads/*; do
    [ -f "$file" ] || continue

    curl -f \
      -F "file=@$file" \
      https://api.example.com/upload
done
```

For reliable batch jobs, log the filename, HTTP status, and result of each upload.

# 🗁 Uploading Files with Progress Information

cURL displays a transfer progress meter when connected to a terminal.

```bash
curl --progress-bar \
  -T large-file.zip \
  https://example.com/uploads/large-file.zip
```

For multipart uploads:

```bash
curl --progress-bar \
  -F "file=@large-file.zip" \
  https://api.example.com/upload
```

# 🗁 Downloading with Authentication

Protected download endpoints may require authentication.

Bearer token:

```bash
curl -fL \
  -H "Authorization: Bearer $API_TOKEN" \
  -o report.pdf \
  https://api.example.com/reports/annual
```

Basic Authentication:

```bash
curl -fL \
  -u alice \
  -o report.pdf \
  https://api.example.com/reports/annual
```

Cookie-based authentication:

```bash
curl -fL \
  -b cookies.txt \
  -o report.pdf \
  https://example.com/private/report.pdf
```

# 🗁 Downloading with Cookies

Some websites require an authenticated session before allowing downloads.

First, authenticate and save cookies:

```bash
curl -c cookies.txt \
  -X POST https://example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"
```

Then download the protected file:

```bash
curl -fL \
  -b cookies.txt \
  -o private-document.pdf \
  https://example.com/download/report
```

The application may also require CSRF tokens or other session-related headers.

# 🗁 Downloading and Verifying File Integrity

A successful HTTP response does not automatically prove that a downloaded file is complete or correct.

Use a checksum to verify file integrity.

For SHA-256:

```bash
sha256sum archive.zip
```

Compare the result with the checksum published by the trusted download provider.

If a checksum file is available:

```bash
sha256sum -c archive.zip.sha256
```

Example checksum file:

```text
a1b2c3d4e5f6... archive.zip
```

Use the actual checksum supplied by the trusted source.

You can also verify file types:

```bash
file archive.zip
```

For archives, test their integrity with the appropriate utility:

```bash
unzip -t archive.zip
```

For gzip files:

```bash
gzip -t archive.gz
```

# 🗁 Using HTTP Headers for File Transfers

Some servers require specific headers during upload or download.

Example download:

```bash
curl -L \
  -H "Accept: application/pdf" \
  -o report.pdf \
  https://api.example.com/reports/annual
```

Example upload:

```bash
curl -T document.pdf \
  -H "Content-Type: application/pdf" \
  https://api.example.com/files/document.pdf
```

For multipart requests, allow cURL to generate the multipart content type and boundary.

# 🗁 Checking File Transfer Metadata

Use `-I` to request response headers with an HTTP HEAD request.

```bash
curl -I https://example.com/document.pdf
```

Common response headers include:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the media type |
| `Content-Length` | Indicates the representation size when provided |
| `Content-Disposition` | Provides download presentation and filename information |
| `Last-Modified` | Indicates the resource modification time |
| `ETag` | Provides a representation validator |
| `Accept-Ranges` | Indicates supported range request behavior |

You can also inspect selected metadata using `-w`:

```bash
curl -sS -o /dev/null \
  -w "HTTP Status: %{http_code}\nSize: %{size_download}\nContent Type: %{content_type}\n" \
  https://example.com/document.pdf
```

# 🗁 Conditional Downloads

Conditional requests can help avoid downloading a resource unnecessarily.

Use `If-Modified-Since`:

```bash
curl -fL \
  -z last-download.pdf \
  -o latest-download.pdf \
  https://example.com/document.pdf
```

The `-z` or `--time-cond` option sends a time-based conditional request.

Use an ETag with `If-None-Match` when the server provides one:

```bash
curl -H 'If-None-Match: "abc123"' \
  -o document.pdf \
  https://example.com/document.pdf
```

If the representation has not changed, the server may return `304 Not Modified`.

For a `304` response, no new representation body is returned. Design automation scripts to distinguish this result from a successful fresh download.

# 🗁 Downloading Files with Retry

Temporary network failures may interrupt downloads.

Use `--retry` to retry certain transient failures.

```bash
curl -fL \
  --retry 5 \
  --retry-delay 2 \
  -o archive.zip \
  https://example.com/archive.zip
```

Additional retry options:

| Option | Purpose |
|---|---|
| `--retry 5` | Retry eligible failures up to five times |
| `--retry-delay 2` | Wait two seconds between retries |
| `--retry-max-time 120` | Limit the overall retry period |
| `--retry-all-errors` | Retry all errors, including errors that are normally not considered transient |

Use `--retry-all-errors` carefully. Retrying every error may waste time or repeat operations that should not be repeated.

For uploads, ensure the server supports safe retries or use an upload protocol designed for resumability.

# 🗁 Resuming Uploads

Upload resumption is not universally supported by HTTP endpoints.

A server must implement a compatible upload protocol before a client can resume an interrupted upload.

For example, some servers support HTTP range-based or chunked upload mechanisms, while others require the entire file to be uploaded again.

Do not assume that `-C -` provides resumable upload behavior for ordinary HTTP PUT requests.

Follow the server's documented upload protocol.

# 🗁 Using FTP for File Transfers

cURL supports FTP when built with the required protocol support.

Download a file:

```bash
curl -O ftp://ftp.example.com/pub/file.zip
```

Upload a file:

```bash
curl -T file.zip \
  ftp://ftp.example.com/uploads/file.zip
```

FTP authentication:

```bash
curl -u alice \
  -O ftp://ftp.example.com/pub/file.zip
```

For encrypted FTP connections, use FTPS when supported by the server.

```bash
curl --ssl-reqd \
  -u alice \
  -O ftp://ftp.example.com/pub/file.zip
```

FTP and FTPS are different from SFTP. SFTP uses the SSH file transfer protocol.

# 🗁 Using SFTP for File Transfers

cURL supports SFTP when built with the necessary SSH backend.

Download:

```bash
curl -u alice \
  sftp://sftp.example.com/home/alice/document.pdf \
  -o document.pdf
```

Upload:

```bash
curl -u alice \
  -T document.pdf \
  sftp://sftp.example.com/home/alice/document.pdf
```

Use SSH keys where supported:

```bash
curl \
  --key ~/.ssh/id_ed25519 \
  --pubkey ~/.ssh/id_ed25519.pub \
  -u alice \
  sftp://sftp.example.com/home/alice/document.pdf \
  -o document.pdf
```

SFTP server authentication and host-key verification should be configured according to the SSH backend and security requirements.

# 🗁 Parallel File Downloads

cURL supports parallel transfers through options such as `--parallel`.

Example:

```bash
curl --parallel \
  -O https://example.com/file1.zip \
  -O https://example.com/file2.zip \
  -O https://example.com/file3.zip
```

You can also use explicit output names:

```bash
curl --parallel \
  -o file1.zip https://example.com/file1.zip \
  -o file2.zip https://example.com/file2.zip \
  -o file3.zip https://example.com/file3.zip
```

Parallel downloads can improve throughput when multiple independent files are available.

However, the remote server, network connection, and local storage can limit performance.

# 🗁 File Upload and Download Troubleshooting

**Downloaded file is empty**

Possible causes:

* The server returned an empty response.
* The URL points to an API endpoint without a file.
* Authentication failed.
* The server returned an error page.

Inspect the HTTP response:

```bash
curl -i -L \
  https://example.com/document.pdf
```

**Downloaded file is HTML instead of PDF**

Possible causes:

* The request was redirected to a login page.
* The server returned an HTML error page.
* Authentication was missing.
* The URL is incorrect.

Inspect the response content type:

```bash
curl -sS -o /dev/null \
  -w "%{content_type}\n" \
  https://example.com/document.pdf
```

**Download fails after interruption**

Use continuation:

```bash
curl -C - -O \
  https://example.com/large-file.zip
```

Confirm that the server supports range requests.

**Upload returns 413 Content Too Large**

The server or reverse proxy rejected the request because it exceeded a configured request-size limit.

Check the server's upload limits and adjust them where appropriate.

**Upload returns 415 Unsupported Media Type**

The server does not accept the submitted media type.

Check the API documentation and use the required request format.

**Upload returns 403 Forbidden**

Possible causes:

* Missing authentication.
* Insufficient permissions.
* Incorrect destination path.
* Server-side upload restrictions.

Verify the credentials and upload endpoint.

**Upload returns 405 Method Not Allowed**

The endpoint may not support PUT.

Use the documented upload method, such as multipart POST.

**Permission denied**

Possible causes:

* Local file cannot be read.
* Output directory is not writable.
* Remote account lacks upload permission.
* Remote directory does not exist.

Check local and remote permissions.

# 🗁 Practical Download Workflows

**Download a PDF**

```bash
curl -fL \
  -o report.pdf \
  https://example.com/report.pdf
```

**Download using the original filename**

```bash
curl -fLO \
  https://example.com/archive.zip
```

**Download with server-provided filename**

```bash
curl -fLJ \
  -O https://example.com/download?id=123
```

**Resume a download**

```bash
curl -C - -O \
  https://example.com/large-file.zip
```

**Download with authentication**

```bash
curl -fL \
  -H "Authorization: Bearer $API_TOKEN" \
  -o backup.zip \
  https://api.example.com/backup
```

**Download and verify checksum**

```bash
curl -fL \
  -o archive.zip \
  https://example.com/archive.zip

sha256sum archive.zip
```

# 🗁 Practical Upload Workflows

**Upload using PUT**

```bash
curl -T document.pdf \
  https://example.com/uploads/document.pdf
```

**Upload using multipart POST**

```bash
curl https://api.example.com/upload \
  -F "file=@document.pdf"
```

**Upload with metadata**

```bash
curl https://api.example.com/upload \
  -F "title=Annual Report" \
  -F "category=finance" \
  -F "file=@annual-report.pdf"
```

**Upload with bearer authentication**

```bash
curl https://api.example.com/upload \
  -H "Authorization: Bearer $API_TOKEN" \
  -F "file=@document.pdf"
```

**Upload multiple files**

```bash
curl https://api.example.com/upload \
  -F "file1=@document.pdf" \
  -F "file2=@image.png"
```

# 🗁 Complete Automated Download Script

The following Bash script downloads a file, checks the HTTP response, and calculates its SHA-256 checksum.

```bash
#!/usr/bin/env bash

set -euo pipefail

URL="${1:?Usage: $0 URL OUTPUT_FILE}"
OUTPUT="${2:?Usage: $0 URL OUTPUT_FILE}"

TEMP_FILE="${OUTPUT}.part"

cleanup() {
    rm -f "$TEMP_FILE"
}

trap cleanup EXIT

echo "Downloading: $URL"

HTTP_STATUS=$(
    curl -sS -L \
        --retry 3 \
        --retry-delay 2 \
        -o "$TEMP_FILE" \
        -w "%{http_code}" \
        "$URL"
)

if [[ "$HTTP_STATUS" != "200" ]]; then
    echo "Download failed. HTTP status: $HTTP_STATUS"
    exit 1
fi

mv "$TEMP_FILE" "$OUTPUT"

echo "Download completed: $OUTPUT"

sha256sum "$OUTPUT"
```

Usage:

```bash
chmod +x download.sh

./download.sh \
  https://example.com/archive.zip \
  archive.zip
```

This example expects a final HTTP `200` response. APIs that return other successful statuses or partial content need corresponding handling.

# 🗁 Complete Automated Upload Script

The following Bash script uploads a file using multipart form data.

```bash
#!/usr/bin/env bash

set -euo pipefail

FILE="${1:?Usage: $0 FILE}"
API_URL="${2:?Usage: $0 FILE API_URL}"

if [[ ! -f "$FILE" ]]; then
    echo "Error: File not found: $FILE"
    exit 1
fi

if [[ ! -r "$FILE" ]]; then
    echo "Error: File is not readable: $FILE"
    exit 1
fi

if [[ -z "${API_TOKEN:-}" ]]; then
    echo "Error: API_TOKEN is not set."
    exit 1
fi

echo "Uploading: $FILE"

curl -fS \
    -H "Authorization: Bearer $API_TOKEN" \
    -F "file=@$FILE" \
    "$API_URL"

printf '\n%s\n' "Upload completed."
```

Usage:

```bash
export API_TOKEN="your_access_token"

chmod +x upload.sh

./upload.sh \
  document.pdf \
  https://api.example.com/upload
```

The API must support bearer authentication and multipart form uploads.

# 🗁 Best Practices

* Use HTTPS or another secure transfer protocol.
* Use `-f` or `--fail` when HTTP error responses should fail the command.
* Use `-L` when the download endpoint may redirect.
* Use `-o` for predictable output filenames.
* Use `-O` when the URL filename is appropriate.
* Use `-C -` to resume supported downloads.
* Verify downloaded files using checksums.
* Inspect response headers when downloads behave unexpectedly.
* Use `-T` for direct file uploads when the endpoint supports PUT.
* Use `-F` for multipart form uploads.
* Avoid manually setting multipart boundaries.
* Validate local files before uploading.
* Restrict access to downloaded and uploaded sensitive data.
* Avoid exposing credentials in command history.
* Use temporary files when downloading important files.
* Implement retries carefully, especially for non-idempotent upload operations.
* Confirm the server's upload size limits and supported file formats.
* Do not trust filenames or MIME types supplied by clients.
* Log transfer results without recording sensitive file contents or credentials.

# 🗁 Exercises

**Beginner**

* Download a PDF using `-o`.
* Download an image using `-O`.
* Display download progress using `--progress-bar`.
* Upload a text file using `-T`.
* Upload a PDF using multipart form data.

**Intermediate**

* Download a file while following redirects.
* Resume an interrupted download using `-C -`.
* Upload a file with additional metadata fields.
* Download a protected file using a bearer token.
* Save response headers to a separate file.
* Verify a downloaded archive using SHA-256.

**Advanced**

* Write a Bash script that downloads multiple files from a URL list.
* Create a batch upload script that records successful and failed transfers.
* Build an authenticated download workflow using a cookie jar.
* Implement a download script with retries and temporary files.
* Compare PUT uploads and multipart POST uploads.
* Investigate HTTP range requests and resumable transfers.
* Automate parallel downloads while controlling resource usage.

# 🗁 References

* [curl Manual — `--output`](https://curl.se/docs/manpage.html#-o)
* [curl Manual — `--remote-name`](https://curl.se/docs/manpage.html#-O)
* [curl Manual — `--remote-header-name`](https://curl.se/docs/manpage.html#-J)
* [curl Manual — `--upload-file`](https://curl.se/docs/manpage.html#-T)
* [curl Manual — `--continue-at`](https://curl.se/docs/manpage.html#-C)
* [curl Manual — `--range`](https://curl.se/docs/manpage.html#-r)
* [curl Manual — `--form`](https://curl.se/docs/manpage.html#-F)
* [curl Manual — `--retry`](https://curl.se/docs/manpage.html#--retry)
* [curl Manual — `--parallel`](https://curl.se/docs/manpage.html#--parallel)
* [curl Documentation](https://curl.se/docs/)
* [MDN — HTTP Range Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests)
* [MDN — Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)
* [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
