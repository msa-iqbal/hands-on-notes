# How to Remove Forgotten PDF Password Protection in GNU/Linux

Getting locked out of an important PDF document is frustrating, especially when you need to print, edit, or extract information from it.

GNU/Linux provides several open-source utilities for inspecting PDF encryption, auditing passwords for documents you own or are authorized to access, and creating unlocked copies when the required credentials are available.

This guide explains how to use `qpdf`, John the Ripper, `pdf2john`, PDFtk, and Poppler utilities on Ubuntu and other Debian-based distributions.

The process depends on the type of password protection applied to the PDF. Some documents require a password before opening, while others allow viewing but restrict printing, copying, or editing.

# 🗁 Tools We Will Use

The following utilities provide the functionality needed to inspect, audit, and process PDF documents.

| Tool | Purpose |
|---|---|
| `qpdf` | Inspect PDF encryption, validate document structure, and decrypt PDFs when authorized credentials are available |
| John the Ripper | Perform offline password auditing against extracted PDF password hashes |
| `pdf2john` | Extract password-verification data from encrypted PDFs for John the Ripper |
| PDFtk | Manipulate, merge, split, and decrypt PDF documents when the required credentials are available |
| Poppler Utilities | Inspect PDF metadata, extract text, and render PDF pages |

# 🗁 Understanding PDF Password Protection

PDF documents generally support two types of password protection.

| Password Type | Description |
|---|---|
| User Password (Open Password) | Required to open and read the PDF |
| Owner Password (Permissions Password) | Controls restrictions such as printing, editing, and copying content |

**Important distinction:**

* If a PDF requests a password before displaying its pages, it has open-password protection.
* If a PDF opens normally but restricts printing, editing, or copying, it may have permissions restrictions.
* A PDF can use both types of protection simultaneously.

Removing permissions restrictions and recovering an unknown open password are different operations. The appropriate procedure depends on the encryption configuration and the credentials available.

# 🗁 Step 1: Update Ubuntu and Install Required Applications

Open the terminal using `Ctrl + Alt + T`.

Update the package repositories and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the main PDF utilities:

```bash
sudo apt install qpdf pdftk-java john poppler-utils -y
```

Verify the installations:

```bash
qpdf --version
pdftk --version
john --version
pdfinfo -v
```

**Important:** The standard Ubuntu `john` package may not include the `pdf2john` extraction script or every PDF format supported by John the Ripper Jumbo. The PDF extraction utility and required format support must be available before attempting PDF password auditing.

John the Ripper Jumbo documentation and source code are available at:

* [John the Ripper](https://www.openwall.com/john/)
* [John the Ripper GitHub Repository](https://github.com/openwall/john)

# 🗁 Step 2: Locate and Back Up the PDF

Navigate to the directory containing the protected PDF.

For example, if the document is stored in Downloads:

```bash
cd ~/Downloads
```

Create a backup before processing:

```bash
cp protected.pdf protected_backup.pdf
```

Check that both files exist:

```bash
ls -lh protected.pdf protected_backup.pdf
```

Keep the original document unchanged throughout the process.

# 🗁 Step 3: Inspect PDF Encryption

Use `qpdf` to inspect the document's encryption configuration:

```bash
qpdf --show-encryption protected.pdf
```

Inspect its metadata using Poppler's `pdfinfo`:

```bash
pdfinfo protected.pdf
```

Look for the `Encrypted` field in the output.

You can also attempt to extract text:

```bash
pdftotext protected.pdf -
```

Depending on the document's encryption and permissions, the command may extract text, request a password, or report an authentication error.

Do not rely on text extraction alone to determine the complete encryption configuration. Use `qpdf --show-encryption` as the primary inspection command.

# 🗁 Step 4: Handle Permissions Restrictions

If the PDF opens normally but restricts printing, copying, or editing, inspect its encryption settings:

```bash
qpdf --show-encryption protected.pdf
```

If you have the necessary authorization and the document can be accessed without an additional password, create an unencrypted copy:

```bash
qpdf --decrypt protected.pdf unlocked.pdf
```

Validate the output:

```bash
qpdf --check unlocked.pdf
```

Inspect the resulting encryption settings:

```bash
qpdf --show-encryption unlocked.pdf
```

If the PDF requires an owner password that is not available, the command may not be sufficient to remove its restrictions. Use the appropriate authorized credentials or request an unrestricted copy from the document owner.

# 🗁 Step 5: Recover a Forgotten Open Password

When a PDF requires a password before it can be opened, you must first recover the correct password or obtain an accessible copy from its owner.

For your own documents or files you are explicitly authorized to audit, John the Ripper can perform offline password auditing using password-verification data extracted from the PDF.

### 🖆 Locate the pdf2john Utility

Search common system directories for the extraction script:

```bash
find /usr -name 'pdf2john*' 2>/dev/null
```

Depending on the installation, the utility may be named:

```text
pdf2john.pl
pdf2john.py
```

It may also be included in a John the Ripper Jumbo installation.

If the script is not available, install or build an appropriate John the Ripper Jumbo distribution using its official documentation.

Check whether the extraction utility is accessible:

```bash
command -v pdf2john.pl
command -v pdf2john.py
```

If it is installed as a script but not available through `PATH`, use its full filesystem path.

### 🖆 Extract PDF Password-Verification Data

The `pdf2john` utility extracts the information required by John the Ripper to audit a PDF password.

For a Perl-based installation:

```bash
pdf2john.pl protected.pdf > pdf_hash.txt
```

For a Python-based installation:

```bash
python3 /path/to/pdf2john.py protected.pdf > pdf_hash.txt
```

Inspect the generated file:

```bash
ls -lh pdf_hash.txt
```

The output contains PDF encryption and password-verification data. Treat this file as sensitive because it can be used in offline password auditing.

### 🖆 Understand Password Auditing Strategies

John the Ripper supports several password-auditing approaches.

| Strategy | Description |
|---|---|
| Dictionary auditing | Checks candidate passwords from a wordlist |
| Custom wordlists | Uses password candidates prepared for an authorized audit |
| Rule-based auditing | Applies configured variations to candidate passwords |
| Mask-based auditing | Tests candidates matching a known password pattern |
| Incremental auditing | Tests combinations according to a configured character set and length |

The effectiveness of password recovery depends on the password's complexity, the PDF encryption format, the available computing resources, and the auditing strategy.

Long, randomly generated passwords may be computationally impractical to recover.

### 🖆 Check Audit Results

After an authorized audit has completed, inspect the results:

```bash
john --show pdf_hash.txt
```

If John the Ripper identifies a matching password, its output displays the recovered result.

If no password is found, it does not necessarily mean the PDF is damaged. The password may simply be outside the tested candidate space or too computationally expensive to recover.

# 🗁 Step 6: Create an Unlocked PDF Using qpdf

Once you have the correct open password, use `qpdf` to create an unencrypted copy.

```bash
qpdf \
  --password='RECOVERED_PASSWORD' \
  --decrypt \
  protected.pdf \
  unlocked.pdf
```

Replace `RECOVERED_PASSWORD` with the actual PDF password.

The original PDF remains unchanged, and the new document is saved as `unlocked.pdf`.

### 🖆 Avoid Exposing Passwords in Shell History

Passing a password directly through a command-line argument can expose it through shell history or process inspection.

A safer approach is to place the password in a temporary file with restricted permissions.

Create a temporary file:

```bash
umask 077
PASSWORD_FILE=$(mktemp)
```

Read the password without displaying it:

```bash
read -rsp "Enter PDF password: " PDF_PASSWORD
printf '%s' "$PDF_PASSWORD" > "$PASSWORD_FILE"
unset PDF_PASSWORD
echo
```

Run `qpdf` using the password file:

```bash
qpdf \
  --password-file="$PASSWORD_FILE" \
  --decrypt \
  protected.pdf \
  unlocked.pdf
```

Remove the temporary file:

```bash
rm -f "$PASSWORD_FILE"
unset PASSWORD_FILE
```

For reusable scripts, use a shell `trap` to remove temporary credentials automatically when the script exits.

# 🗁 Step 7: Create an Unlocked PDF Using PDFtk

PDFtk provides another method for processing password-protected PDFs.

If you have the required password, use:

```bash
pdftk protected.pdf \
  input_pw 'RECOVERED_PASSWORD' \
  output unlocked.pdf
```

The `input_pw` option supplies the password required to read the input document.

Check the generated file:

```bash
qpdf --check unlocked.pdf
```

PDFtk is also useful for other PDF operations, including merging, splitting, rotating, and extracting document information.

# 🗁 Step 8: Verify the Unlocked PDF

Before deleting or archiving the original document, verify the output.

Check whether encryption remains:

```bash
qpdf --show-encryption unlocked.pdf
```

Check the PDF structure:

```bash
qpdf --check unlocked.pdf
```

Inspect document metadata:

```bash
pdfinfo unlocked.pdf
```

Compare the original and output file sizes:

```bash
ls -lh protected.pdf unlocked.pdf
```

Finally, open the output in the default PDF viewer:

```bash
xdg-open unlocked.pdf
```

Verify that:

* All pages are present.
* Text and images render correctly.
* The document opens without requesting the removed password.
* Expected printing, copying, or editing functionality is available.
* Digital signatures and other document properties have not been unintentionally affected.

# 🗁 Useful Linux PDF Commands

Keep this reference table available for common PDF troubleshooting tasks.

| Command | Purpose |
|---|---|
| `qpdf --version` | Display the installed qpdf version |
| `qpdf --check file.pdf` | Check PDF structural integrity |
| `qpdf --show-encryption file.pdf` | Inspect PDF encryption settings and permissions |
| `qpdf --decrypt input.pdf output.pdf` | Create an unencrypted copy when permitted |
| `pdfinfo file.pdf` | Display PDF metadata and encryption information |
| `pdftotext file.pdf -` | Extract PDF text to the terminal |
| `pdftoppm -png file.pdf page` | Convert PDF pages into PNG images |
| `pdftk input.pdf dump_data` | Display PDF document metadata |
| `pdftk input.pdf burst` | Split a PDF into individual pages |
| `pdftk file1.pdf file2.pdf cat output merged.pdf` | Merge PDF documents |
| `pdftk input.pdf input_pw 'PASSWORD' output output.pdf` | Process a password-protected PDF using its password |

# 🗁 Troubleshooting

### 🖆 qpdf Reports an Incorrect Password

Possible causes include:

* The supplied password contains a typing error.
* Uppercase or lowercase characters do not match.
* The password contains special characters or spaces.
* The password belongs to a different PDF.
* The document uses a different password than expected.

Verify the credentials and retry.

### 🖆 pdf2john Is Not Found

The extraction script may not be installed or may not be included in the standard John the Ripper package.

Search for it:

```bash
find /usr /opt -name 'pdf2john*' 2>/dev/null
```

If it is unavailable, consult the official John the Ripper Jumbo repository and installation documentation.

### 🖆 John the Ripper Does Not Recognize the Hash

Possible causes include:

* The installed John the Ripper version lacks the required PDF format support.
* The wrong extraction utility was used.
* The hash file is empty or incorrectly generated.
* The PDF encryption format is unsupported by the installed build.

Check the John the Ripper installation and the generated hash file.

### 🖆 The Output PDF Is Still Encrypted

Inspect the output:

```bash
qpdf --show-encryption unlocked.pdf
```

If encryption remains, verify that the correct password was supplied and that the operation completed successfully.

### 🖆 The Output PDF Is Damaged

Check the file structure:

```bash
qpdf --check unlocked.pdf
```

If the document reports structural errors, retry using an unchanged backup of the original PDF and inspect the command output for processing errors.

# 🗁 Important Considerations

* Only process documents you own or are authorized to access.
* Keep an untouched backup of the original PDF.
* Treat extracted password-verification data as sensitive.
* Avoid exposing passwords through shell history, scripts, or shared logs.
* Do not upload confidential documents to unknown online PDF-processing services.
* Removing encryption may invalidate existing digital signatures.
* An unencrypted PDF can be accessed by anyone who obtains the file.
* Password recovery is not guaranteed, particularly for long, randomly generated passwords.
* Keep the original encrypted document when it is required for archival or compliance purposes.

# 🗁 Summary

GNU/Linux provides several useful tools for PDF inspection and password management.

* `qpdf` inspects encryption and creates unencrypted copies when the required credentials are available.
* John the Ripper can audit password-verification data extracted from authorized PDF files.
* `pdf2john` prepares PDF password-verification data for John the Ripper.
* PDFtk provides additional PDF manipulation and password-based processing capabilities.
* Poppler utilities help inspect metadata, extract text, and render PDF pages.

The most important distinction is between removing permissions restrictions and recovering a forgotten open password. Understanding the encryption type helps determine the correct workflow and avoid unnecessary processing.
