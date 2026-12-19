# Document File Extensions

Document files store written information, reports, letters, presentations, spreadsheets, forms, books, and other digital publications.

They are widely used in business, education, software development, administration, research, and personal productivity.

Document formats can contain:

* Plain text and formatted text.
* Paragraphs and headings.
* Tables and spreadsheets.
* Images and illustrations.
* Charts and diagrams.
* Hyperlinks and references.
* Page layouts and typography.
* Metadata and embedded objects.
* Digital signatures and annotations.

Common document file extensions include:

* `.pdf`
* `.doc`
* `.docx`
* `.odt`
* `.rtf`
* `.txt`
* `.md`
* `.tex`
* `.xls`
* `.xlsx`
* `.ods`
* `.csv`
* `.ppt`
* `.pptx`
* `.odp`
* `.epub`
* `.mobi`

Different extensions represent different document structures and capabilities. A document extension does not necessarily indicate which application created the file.

# 🗁 Document File Categories

Document files can be grouped according to their primary purpose.

| Category | Common Extensions | Purpose |
|---|---|---|
| Word processing | `.doc`, `.docx`, `.odt`, `.rtf` | Letters, reports, and written documents |
| Portable documents | `.pdf`, `.xps` | Fixed-layout documents and publications |
| Plain text | `.txt`, `.text` | Unformatted text |
| Markup and technical documents | `.md`, `.markdown`, `.tex` | Documentation and technical writing |
| Spreadsheets | `.xls`, `.xlsx`, `.ods`, `.csv` | Tabular data and calculations |
| Presentations | `.ppt`, `.pptx`, `.odp` | Slides and presentations |
| Electronic books | `.epub`, `.mobi`, `.azw`, `.azw3` | Digital books |
| Rich text and publishing | `.rtf`, `.odt`, `.pmd` | Formatted text and publishing workflows |
| Specialized documents | `.pages`, `.numbers`, `.key` | Apple productivity documents |

# 🗁 Microsoft Word Document Extensions

Microsoft Word is widely used for creating, editing, and sharing formatted documents.

| Extension | Description | Common Usage |
|---|---|---|
| `.doc` | Legacy Microsoft Word document | Older Word documents |
| `.docx` | Office Open XML Word document | Modern Word documents |
| `.docm` | Macro-enabled Word document | Documents containing VBA macros |
| `.dot` | Legacy Word template | Older document templates |
| `.dotx` | Word template | Reusable document templates |
| `.dotm` | Macro-enabled Word template | Templates containing macros |

Example filenames:

```text
report.docx
proposal.docx
invoice.docx
template.dotx
automation.docm
```

The `.docx` format is based on Office Open XML and stores document content in a ZIP-based package containing XML files and related resources.

A typical DOCX package contains:

```text
document.docx
│
├── [Content_Types].xml
├── _rels/
└── word/
    ├── document.xml
    ├── styles.xml
    ├── settings.xml
    ├── numbering.xml
    └── media/
```

# 🗁 OpenDocument Text Extensions

OpenDocument Format is an open document standard maintained by OASIS.

| Extension | Description | Common Usage |
|---|---|---|
| `.odt` | OpenDocument Text | Word processing documents |
| `.ott` | OpenDocument Text Template | Reusable document templates |
| `.fodt` | Flat OpenDocument Text | XML-based text document |
| `.sxw` | Legacy OpenOffice Writer document | Older office documents |

OpenDocument files are supported by applications such as LibreOffice and Apache OpenOffice.

Example:

```text
report.odt
letter.odt
template.ott
```

# 🗁 Portable Document Extensions

Portable document formats preserve document layout across supported platforms and applications.

| Extension | Description | Common Usage |
|---|---|---|
| `.pdf` | Portable Document Format | Reports, forms, manuals, and publications |
| `.xps` | XML Paper Specification | Fixed-layout documents |
| `.oxps` | OpenXPS | Fixed-layout documents |
| `.pdfa` | Informal filename convention for PDF/A documents | Long-term document preservation |

PDF is widely used because it can preserve fonts, graphics, layout, and page structure.

Example filenames:

```text
annual-report.pdf
technical-manual.pdf
application-form.pdf
```

PDF/A is a family of PDF profiles designed for long-term preservation. A `.pdf` filename alone does not indicate whether a document conforms to PDF/A.

Inspect a PDF:

```bash
file report.pdf
```

Extract text using Poppler:

```bash
pdftotext report.pdf output.txt
```

Display PDF metadata:

```bash
pdfinfo report.pdf
```

# 🗁 Rich Text and Plain Text Extensions

| Extension | Description | Common Usage |
|---|---|---|
| `.txt` | Plain text document | Notes and unformatted content |
| `.text` | Alternative plain text extension | General text |
| `.rtf` | Rich Text Format | Formatted text documents |
| `.md` | Markdown document | Technical documentation |
| `.markdown` | Markdown document | Documentation and notes |
| `.tex` | LaTeX source document | Academic and technical publishing |
| `.rst` | reStructuredText document | Python documentation |
| `.adoc` | AsciiDoc document | Technical documentation |
| `.asciidoc` | AsciiDoc document | Technical publishing |
| `.org` | Emacs Org-mode document | Notes and task management |

Example: `notes.rtf`

RTF supports formatting instructions and can be opened by many word-processing applications.

Example: `notes.md`

```markdown
# Project Documentation

This project contains technical documentation.

## Features

- Authentication
- API integration
- Database support
```

# 🗁 Spreadsheet File Extensions

Spreadsheet files organize information into rows, columns, cells, formulas, and worksheets.

| Extension | Description | Common Usage |
|---|---|---|
| `.xls` | Legacy Microsoft Excel workbook | Older spreadsheets |
| `.xlsx` | Office Open XML spreadsheet | Modern Excel workbooks |
| `.xlsm` | Macro-enabled Excel workbook | Spreadsheets with VBA macros |
| `.xlsb` | Excel binary workbook | Binary spreadsheet storage |
| `.xlt` | Legacy Excel template | Older spreadsheet templates |
| `.xltx` | Excel template | Reusable spreadsheet templates |
| `.xltm` | Macro-enabled Excel template | Templates containing macros |
| `.ods` | OpenDocument Spreadsheet | LibreOffice and OpenOffice spreadsheets |
| `.ots` | OpenDocument Spreadsheet Template | Spreadsheet templates |
| `.fods` | Flat OpenDocument Spreadsheet | XML-based spreadsheet |
| `.csv` | Comma-Separated Values | Tabular data exchange |
| `.tsv` | Tab-Separated Values | Tabular data exchange |

Example filenames:

```text
attendance.xlsx
monthly-report.xlsx
budget.xlsm
inventory.ods
employees.csv
```

CSV files contain tabular text rather than a complete spreadsheet workbook. They do not normally preserve spreadsheet formulas, formatting, charts, or multiple worksheets.

# 🗁 Presentation File Extensions

Presentation formats store slides containing text, images, shapes, animations, and multimedia content.

| Extension | Description | Common Usage |
|---|---|---|
| `.ppt` | Legacy Microsoft PowerPoint presentation | Older presentations |
| `.pptx` | Office Open XML presentation | Modern PowerPoint presentations |
| `.pptm` | Macro-enabled PowerPoint presentation | Presentations with VBA macros |
| `.pps` | Legacy PowerPoint slideshow | Older slideshow files |
| `.ppsx` | PowerPoint slideshow | Presentations that open as slideshows |
| `.ppsm` | Macro-enabled PowerPoint slideshow | Slideshow with macros |
| `.pot` | Legacy PowerPoint template | Older presentation templates |
| `.potx` | PowerPoint template | Reusable presentation templates |
| `.potm` | Macro-enabled PowerPoint template | Templates containing macros |
| `.odp` | OpenDocument Presentation | LibreOffice presentations |
| `.otp` | OpenDocument Presentation Template | Presentation templates |
| `.fodp` | Flat OpenDocument Presentation | XML-based presentation |

Example filenames:

```text
project-presentation.pptx
training-slides.pptx
company-template.potx
lecture.odp
```

# 🗁 Electronic Book Extensions

Electronic book formats are designed for reading digital publications on computers, tablets, e-readers, and mobile devices.

| Extension | Description | Common Usage |
|---|---|---|
| `.epub` | Electronic Publication | Open e-book standard |
| `.mobi` | Mobipocket e-book format | Legacy e-book compatibility |
| `.azw` | Amazon Kindle e-book format | Kindle publications |
| `.azw3` | Kindle Format 8 | Kindle e-books |
| `.kfx` | Kindle Format 10 | Kindle publications |
| `.fb2` | FictionBook 2 | Electronic books |
| `.lit` | Microsoft Reader format | Legacy e-books |
| `.djvu` | DjVu document format | Scanned books and documents |
| `.cbz` | Comic Book ZIP archive | Digital comics |
| `.cbr` | Comic Book RAR archive | Digital comics |

EPUB is based on web technologies and packages publication content, stylesheets, navigation information, and metadata.

# 🗁 Technical and Academic Document Extensions

These extensions are commonly used in research, technical writing, scientific publishing, and documentation.

| Extension | Description | Common Usage |
|---|---|---|
| `.tex` | LaTeX source | Academic papers and technical documents |
| `.bib` | BibTeX bibliography | Academic references |
| `.bst` | BibTeX style file | Bibliography formatting |
| `.cls` | LaTeX document class | Document layout and structure |
| `.sty` | LaTeX package | Reusable document formatting |
| `.rst` | reStructuredText | Technical documentation |
| `.adoc` | AsciiDoc | Technical documentation |
| `.org` | Org-mode document | Notes and structured documents |
| `.ipynb` | Jupyter Notebook | Interactive technical documents |
| `.qmd` | Quarto document | Scientific and technical publishing |
| `.rmd` | R Markdown document | Reproducible research |

Example: `paper.tex`

```latex
\documentclass{article}

\title{Example Research Paper}
\author{Author Name}
\date{\today}

\begin{document}

\maketitle

\section{Introduction}

This is an example academic document.

\end{document}
```

# 🗁 Apple Productivity Document Extensions

Apple productivity applications use their own document formats.

| Extension | Application | Description |
|---|---|---|
| `.pages` | Apple Pages | Word-processing document |
| `.numbers` | Apple Numbers | Spreadsheet document |
| `.key` | Apple Keynote | Presentation document |

These formats are associated with Apple's productivity ecosystem.

# 🗁 Document Format Comparison

| Format | Editable | Layout Preservation | Open Standard |
|---|---|---|---|
| DOCX | Yes | Good | Yes, Office Open XML |
| ODT | Yes | Good | Yes, OpenDocument |
| PDF | Limited without editing software | Excellent | Yes, standardized |
| RTF | Yes | Moderate | Published specification |
| TXT | Yes | No rich layout | Simple text format |
| Markdown | Yes | Renderer-dependent | Open syntax ecosystem |
| XLSX | Yes | Spreadsheet layout | Yes, Office Open XML |
| ODS | Yes | Spreadsheet layout | Yes, OpenDocument |
| PPTX | Yes | Presentation layout | Yes, Office Open XML |
| ODP | Yes | Presentation layout | Yes, OpenDocument |
| EPUB | Yes, with appropriate tools | Reflowable by design | Yes, W3C specification |

# 🗁 Document Format Conversion

Documents can be converted between formats using compatible applications and command-line utilities.

Common conversion examples:

| Conversion | Tool |
|---|---|
| DOCX to PDF | LibreOffice |
| ODT to PDF | LibreOffice |
| Markdown to PDF | Pandoc |
| Markdown to DOCX | Pandoc |
| HTML to PDF | Browser or document conversion tools |
| PDF to text | Poppler `pdftotext` |
| CSV to XLSX | Spreadsheet applications or programming libraries |

Convert DOCX to PDF using LibreOffice:

```bash
libreoffice --headless --convert-to pdf report.docx
```

Convert Markdown to DOCX using Pandoc:

```bash
pandoc document.md -o document.docx
```

Convert Markdown to PDF using Pandoc:

```bash
pandoc document.md -o document.pdf
```

PDF generation through Pandoc may require an appropriate PDF engine.

Convert PDF to text:

```bash
pdftotext report.pdf report.txt
```

Conversion quality depends on the source format, destination format, fonts, embedded resources, and conversion software.

# 🗁 Inspecting Document Files

**Linux**

Identify document formats:

```bash
file report.pdf
file report.docx
file spreadsheet.xlsx
```

Find PDF files:

```bash
find . -type f -name "*.pdf"
```

Find Word documents:

```bash
find . -type f \( -name "*.doc" -o -name "*.docx" \)
```

Find spreadsheet files:

```bash
find . -type f \( -name "*.xls" -o -name "*.xlsx" -o -name "*.ods" \)
```

**Windows PowerShell**

Find PDF files:

```powershell
Get-ChildItem -Path . -Recurse -Filter "*.pdf" -File
```

Find Word documents:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object { $_.Extension -in ".doc", ".docx", ".odt" }
```

Find presentation files:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object { $_.Extension -in ".ppt", ".pptx", ".odp" }
```

# 🗁 Working with Document Files Programmatically

Documents can be generated, read, and modified using programming libraries.

**Python: Word Documents**

The `python-docx` package can create and modify DOCX documents.

Install:

```bash
pip install python-docx
```

Create a document:

```python
from docx import Document

document = Document()

document.add_heading("Project Report", level=1)
document.add_paragraph("This is an example report.")

document.save("report.docx")
```

**Python: PDF Documents**

The `reportlab` package can generate PDF documents.

Install:

```bash
pip install reportlab
```

Create a PDF:

```python
from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas

pdf = canvas.Canvas("report.pdf", pagesize=A4)

pdf.drawString(72, 780, "Project Report")
pdf.drawString(72, 750, "This is an example PDF document.")

pdf.save()
```

**Python: Excel Documents**

The `openpyxl` package can create and modify XLSX workbooks.

Install:

```bash
pip install openpyxl
```

Create a spreadsheet:

```python
from openpyxl import Workbook

workbook = Workbook()
sheet = workbook.active

sheet["A1"] = "Name"
sheet["B1"] = "Department"

sheet.append(["Alice", "IT"])
sheet.append(["John", "HR"])

workbook.save("employees.xlsx")
```

# 🗁 Document File Security

Document files can contain more than visible text. Some formats support embedded scripts, macros, external references, attachments, or other active content.

Security practices:

* Do not open unexpected documents from untrusted sources.
* Scan downloaded documents when appropriate.
* Disable macros unless they are required and trusted.
* Avoid enabling active content from unknown documents.
* Validate file types during uploads.
* Do not rely exclusively on filename extensions.
* Protect documents containing confidential information.
* Use encryption or access controls when required.
* Remove sensitive metadata before public distribution when appropriate.
* Keep document-processing applications updated.
* Treat embedded links and attachments carefully.
* Use trusted tools to inspect suspicious files.

# 🗁 Common Document File Mistakes

| Mistake | Explanation |
|---|---|
| Renaming DOCX to PDF | Changing an extension does not convert the document |
| Confusing DOC and DOCX | They use different underlying formats |
| Treating CSV as an Excel workbook | CSV stores tabular text, not complete workbook features |
| Assuming PDF is always editable | PDF editing requires suitable software and may be limited |
| Confusing EPUB with MOBI | They are different e-book formats |
| Assuming all PDF files are searchable | Scanned PDFs may contain images without an OCR text layer |
| Treating `.docm` as an ordinary DOCX | DOCM supports macros |
| Assuming every document extension is an open standard | Some formats are proprietary or application-specific |

# 🗁 Choosing the Appropriate Document Format

| Requirement | Recommended Format |
|---|---|
| General office documents | `.docx` or `.odt` |
| Sharing fixed-layout documents | `.pdf` |
| Simple notes | `.txt` |
| Technical documentation | `.md` |
| Academic writing | `.tex` |
| Bibliography management | `.bib` |
| Spreadsheet calculations | `.xlsx` or `.ods` |
| Simple tabular data exchange | `.csv` |
| Business presentations | `.pptx` or `.odp` |
| Digital books | `.epub` |
| Reproducible research | `.ipynb`, `.qmd`, or `.rmd` |

# 🗁 Best Practices

* Choose document formats according to the intended audience and application.
* Prefer widely supported formats for document exchange.
* Use PDF when preserving a final layout is important.
* Use DOCX or ODT when collaborative editing is required.
* Use CSV for simple tabular data exchange.
* Preserve original files before converting formats.
* Verify document formatting after conversion.
* Use accessible document structures, including headings and meaningful alternative text.
* Keep fonts and linked resources available when required.
* Protect confidential documents with appropriate access controls.
* Maintain backups of important documents.
* Avoid unnecessary format conversions that may cause data loss.

# 🗁 Official References

* [Microsoft – Office Open XML Formats](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-oi29500/)
* [OASIS – OpenDocument Format](https://www.oasis-open.org/standard/odf/)
* [Adobe – PDF Reference and Documentation](https://opensource.adobe.com/dc-acrobat-sdk-docs/)
* [PDF Association](https://pdfa.org/)
* [W3C – EPUB Specifications](https://www.w3.org/TR/epub-33/)
* [RFC 4180 – CSV Format](https://www.rfc-editor.org/rfc/rfc4180)
* [The Document Foundation – LibreOffice](https://www.libreoffice.org/)
* [Pandoc Documentation](https://pandoc.org/MANUAL.html)
* [Python – python-docx](https://python-docx.readthedocs.io/)
* [ReportLab Documentation](https://docs.reportlab.com/)
* [OpenPyXL Documentation](https://openpyxl.readthedocs.io/)
