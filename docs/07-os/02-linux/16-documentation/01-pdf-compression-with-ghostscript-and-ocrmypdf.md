# PDF Compression with Ghostscript and OCRmyPDF

PDF files are widely used for documents, reports, scanned records, invoices, manuals, and digital archives. However, PDFs containing high-resolution images or scanned pages can become unnecessarily large.

Linux provides several command-line tools for optimizing PDF files. Two particularly useful tools are:

* **Ghostscript:** Processes PDF and PostScript files, optimizes images, and reduces PDF file size.
* **OCRmyPDF:** Adds searchable text layers to scanned PDFs using Optical Character Recognition (OCR), with options for image optimization and PDF processing.

This guide explains how to install, configure, and use both tools on Ubuntu and other Debian-based Linux distributions.

# 🗁 Ghostscript vs OCRmyPDF

| Feature | Ghostscript | OCRmyPDF |
|---|---|---|
| Main purpose | PDF processing and optimization | OCR and searchable PDFs |
| Image compression | Yes | Yes |
| Text recognition | No | Yes |
| Scanned PDF processing | Yes | Yes |
| Searchable text layer | No | Yes |
| PDF conversion | Yes | Yes |
| Command-line interface | Yes | Yes |

Choose Ghostscript when you primarily need to reduce PDF size or optimize existing PDF files.

Choose OCRmyPDF when you need to make scanned documents searchable or add an OCR text layer.

# 🗁 Install Ghostscript

Update the package index:

```bash
sudo apt update
```

Install Ghostscript:

```bash
sudo apt install ghostscript -y
```

Verify the installation:

```bash
gs --version
```

Display available command-line options:

```bash
gs --help
```

Ghostscript is commonly available through the Ubuntu package repositories.

# 🗁 Install OCRmyPDF

OCRmyPDF depends on several components, including Tesseract OCR and PDF processing utilities.

Install it using APT:

```bash
sudo apt update
sudo apt install ocrmypdf tesseract-ocr qpdf -y
```

Verify the installation:

```bash
ocrmypdf --version
```

Check the Tesseract installation:

```bash
tesseract --version
```

Check available OCR languages:

```bash
tesseract --list-langs
```

For additional languages, install the corresponding language package.

For example, English:

```bash
sudo apt install tesseract-ocr-eng -y
```

Bengali:

```bash
sudo apt install tesseract-ocr-ben -y
```

# 🗁 Install Additional PDF Utilities

Several utilities make PDF inspection and processing easier.

```bash
sudo apt install poppler-utils qpdf pdfinfo -y
```

Useful commands include:

| Tool | Purpose |
|---|---|
| `pdfinfo` | Display PDF metadata and page information |
| `pdftotext` | Extract text from PDF files |
| `pdfimages` | Extract embedded images |
| `qpdf` | Inspect, transform, and validate PDF structures |
| `pdftoppm` | Convert PDF pages into images |
| `pdfseparate` | Extract individual PDF pages |
| `pdfunite` | Merge PDF files |

# 🗁 Inspect PDF Files

Before compressing a PDF, inspect its metadata and current size.

Display PDF information:

```bash
pdfinfo document.pdf
```

Check the file size:

```bash
ls -lh document.pdf
```

Get the exact size in bytes:

```bash
stat -c '%n: %s bytes' document.pdf
```

Check the number of pages:

```bash
pdfinfo document.pdf | grep Pages
```

Inspect the PDF structure:

```bash
qpdf --check document.pdf
```

These commands help identify the original file's page count, metadata, and structural issues.

# 🗁 Basic Ghostscript Compression

Ghostscript provides predefined PDF compatibility and image-quality settings through its `PDFSETTINGS` parameter.

Common profiles include:

| Profile | Intended use |
|---|---|
| `/screen` | Smaller files, lower image resolution |
| `/ebook` | Moderate compression and readable quality |
| `/printer` | Higher-quality printing |
| `/prepress` | Higher-quality professional printing |
| `/default` | General-purpose processing |

Compress a PDF using the screen profile:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dPDFSETTINGS=/screen \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -sOutputFile=compressed.pdf \
   document.pdf
```

Use the ebook profile for a balance between file size and readability:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dPDFSETTINGS=/ebook \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -sOutputFile=compressed.pdf \
   document.pdf
```

Use the printer profile when image quality is more important:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dPDFSETTINGS=/printer \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -sOutputFile=compressed.pdf \
   document.pdf
```

The profiles are presets, not guaranteed compression ratios. The resulting file may become smaller, remain similar in size, or even become larger depending on the original PDF.

# 🗁 Understanding Ghostscript Options

| Option | Description |
|---|---|
| `-sDEVICE=pdfwrite` | Uses the PDF-writing output device |
| `-dCompatibilityLevel=1.4` | Sets the output PDF compatibility level |
| `-dPDFSETTINGS=/ebook` | Selects a predefined quality profile |
| `-dNOPAUSE` | Processes pages without interactive pauses |
| `-dQUIET` | Reduces informational output |
| `-dBATCH` | Exits after processing |
| `-sOutputFile=` | Specifies the output filename |

Always write the result to a different file rather than overwriting the original.

# 🗁 Custom Ghostscript Image Compression

Predefined profiles are convenient, but custom parameters provide more control over image processing.

For example, configure downsampling for color and grayscale images:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -dDownsampleColorImages=true \
   -dColorImageResolution=150 \
   -dDownsampleGrayImages=true \
   -dGrayImageResolution=150 \
   -dDownsampleMonoImages=true \
   -dMonoImageResolution=300 \
   -sOutputFile=custom-compressed.pdf \
   document.pdf
```

This configuration requests:

* Color images at approximately 150 DPI.
* Grayscale images at approximately 150 DPI.
* Monochrome images at approximately 300 DPI.

The actual output depends on the input PDF, image types, and Ghostscript's processing decisions.

For documents containing small text or detailed diagrams, test different resolutions before applying compression to an entire archive.

# 🗁 Compress PDFs with JPEG Quality

Ghostscript supports JPEG quality controls for applicable image data.

Example:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -dAutoFilterColorImages=false \
   -dColorImageFilter=/DCTEncode \
   -dJPEGQ=75 \
   -sOutputFile=jpeg-compressed.pdf \
   document.pdf
```

The `-dJPEGQ` parameter controls JPEG encoding quality when JPEG encoding is used.

Lower quality values can reduce file size but introduce visible compression artifacts.

This approach is most useful for image-heavy documents. It is not a universal way to compress every PDF object.

# 🗁 Optimize Scanned PDFs

Scanned PDFs often contain large raster images instead of searchable text.

Ghostscript can reduce image dimensions and re-encode image data, but it does not create a searchable text layer.

For example:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dPDFSETTINGS=/ebook \
   -dNOPAUSE \
   -dQUIET \
   -dBATCH \
   -sOutputFile=scanned-compressed.pdf \
   scanned-document.pdf
```

After compression, inspect the result visually.

Pay particular attention to:

* Small text.
* Tables and numerical values.
* Signatures.
* Stamps.
* Handwritten annotations.
* Fine lines and diagrams.

# 🗁 Introduction to OCR

Optical Character Recognition converts text visible in scanned images into machine-readable text.

A scanned PDF may visually contain text while having no actual text objects that applications can search or select.

OCRmyPDF solves this by recognizing text and adding a searchable text layer to the PDF.

```mermaid
flowchart TD
    A[Scanned PDF] --> B[Image Processing]
    B --> C[Tesseract OCR]
    C --> D[Recognized Text]
    D --> E[Searchable PDF]
    E --> F[Text Search and Copy]
```

# 🗁 Basic OCRmyPDF Usage

Create a searchable PDF:

```bash
ocrmypdf input.pdf searchable.pdf
```

OCRmyPDF processes pages and adds a text layer where appropriate.

The original PDF remains unchanged.

# 🗁 Specify OCR Language

Specify English OCR:

```bash
ocrmypdf -l eng input.pdf searchable.pdf
```

Specify Bengali OCR:

```bash
ocrmypdf -l ben input.pdf searchable.pdf
```

Use multiple languages when the document contains more than one language:

```bash
ocrmypdf -l eng+ben input.pdf searchable.pdf
```

The corresponding Tesseract language data must be installed.

# 🗁 Deskew Scanned Documents

Scanned pages may be slightly rotated or misaligned.

OCRmyPDF can automatically correct page skew:

```bash
ocrmypdf --deskew input.pdf searchable.pdf
```

Deskewing is particularly useful for documents scanned through physical scanners or mobile applications.

# 🗁 Clean Scanned Documents

Use OCRmyPDF's cleaning option:

```bash
ocrmypdf --clean input.pdf searchable.pdf
```

The `--clean` option processes page images to improve their appearance for OCR while preserving the original page image in the output workflow.

For more aggressive processing, use:

```bash
ocrmypdf --clean-final input.pdf searchable.pdf
```

`--clean-final` applies the cleaned image to the final PDF pages. Inspect the result carefully because cleaning can remove or alter faint details.

# 🗁 Rotate Incorrectly Scanned Pages

Automatically detect and correct page orientation:

```bash
ocrmypdf --rotate-pages input.pdf searchable.pdf
```

Combine rotation correction and deskewing:

```bash
ocrmypdf --rotate-pages --deskew input.pdf searchable.pdf
```

These options are useful for documents containing pages scanned in different orientations.

# 🗁 Compress PDFs with OCRmyPDF

OCRmyPDF provides image optimization options.

Use its optimization levels:

```bash
ocrmypdf --optimize 1 input.pdf optimized.pdf
```

The available levels are:

| Level | Description |
|---|---|
| `0` | Disable optimization |
| `1` | Lossless optimization |
| `2` | More aggressive optimization |
| `3` | Maximum optimization effort |

Higher optimization levels may alter image quality or increase processing time. Compare the output against the original before choosing a level for important documents.

# 🗁 OCR and Compression Together

Combine OCR, rotation correction, deskewing, and optimization:

```bash
ocrmypdf \
   -l eng \
   --rotate-pages \
   --deskew \
   --optimize 1 \
   input.pdf \
   output.pdf
```

For Bengali and English documents:

```bash
ocrmypdf \
   -l eng+ben \
   --rotate-pages \
   --deskew \
   --optimize 1 \
   input.pdf \
   output.pdf
```

This workflow is useful for scanned reports, administrative records, and archived documents.

# 🗁 Handle Existing OCR Text

OCRmyPDF normally avoids unnecessarily reprocessing pages that already contain text.

To force OCR processing, use:

```bash
ocrmypdf --force-ocr input.pdf output.pdf
```

This rasterizes page content before applying OCR. It can affect existing vector content, text quality, and document structure.

Use it only when the existing text layer is incorrect or unsuitable.

If you want to preserve existing text and OCR only pages without text, use:

```bash
ocrmypdf --skip-text input.pdf output.pdf
```

If a PDF contains pages with existing text that need to be preserved while other pages need OCR, choose the appropriate processing mode rather than blindly forcing OCR.

# 🗁 Extract Text from PDFs

After OCR processing, extract searchable text using Poppler:

```bash
pdftotext searchable.pdf output.txt
```

Preserve the approximate page layout:

```bash
pdftotext -layout searchable.pdf output.txt
```

Read the extracted text:

```bash
cat output.txt
```

Search for a particular phrase:

```bash
grep -i "invoice number" output.txt
```

This provides a convenient way to verify whether OCR generated useful text.

# 🗁 Compare Original and Compressed File Sizes

Check both files:

```bash
ls -lh document.pdf compressed.pdf
```

Calculate the percentage reduction:

```bash
original=$(stat -c '%s' document.pdf)
compressed=$(stat -c '%s' compressed.pdf)

awk -v original="$original" -v compressed="$compressed" \
'BEGIN {
    if (original <= 0) {
        print "Invalid original file size"
        exit 1
    }

    reduction = (original - compressed) / original * 100

    printf "Original: %.2f MB\n", original / 1048576
    printf "Compressed: %.2f MB\n", compressed / 1048576
    printf "Size reduction: %.2f%%\n", reduction
}'
```

A positive reduction means the output is smaller. A negative result means the output is larger.

# 🗁 Batch Compress PDFs

To compress every PDF in the current directory using Ghostscript:

```bash
mkdir -p compressed

for file in *.pdf; do
    [ -f "$file" ] || continue

    filename="${file%.pdf}"

    gs -sDEVICE=pdfwrite \
       -dCompatibilityLevel=1.4 \
       -dPDFSETTINGS=/ebook \
       -dNOPAUSE \
       -dQUIET \
       -dBATCH \
       -sOutputFile="compressed/${filename}-compressed.pdf" \
       "$file"
done
```

This script:

1. Finds PDF files in the current directory.
2. Creates a `compressed` directory.
3. Processes each PDF.
4. Saves the output using a separate filename.
5. Preserves the original files.

# 🗁 Batch OCR PDFs

Process every PDF in the current directory:

```bash
mkdir -p searchable

for file in *.pdf; do
    [ -f "$file" ] || continue

    filename="${file%.pdf}"

    ocrmypdf \
       -l eng \
       --deskew \
       --rotate-pages \
       --optimize 1 \
       "$file" \
       "searchable/${filename}-searchable.pdf"
done
```

For Bengali and English documents, replace `-l eng` with:

```bash
-l eng+ben
```

# 🗁 Validate Output PDFs

Check the generated PDF structure:

```bash
qpdf --check compressed.pdf
```

Inspect metadata:

```bash
pdfinfo compressed.pdf
```

Extract text:

```bash
pdftotext compressed.pdf -
```

Check the page count:

```bash
pdfinfo compressed.pdf | grep Pages
```

Validation should include both structural checks and visual inspection.

A structurally valid PDF is not necessarily a visually correct PDF.

# 🗁 Common Troubleshooting

**Ghostscript command not found**

Install Ghostscript:

```bash
sudo apt update
sudo apt install ghostscript -y
```

Verify:

```bash
gs --version
```

**OCRmyPDF command not found**

Install OCRmyPDF:

```bash
sudo apt install ocrmypdf -y
```

Verify:

```bash
ocrmypdf --version
```

**Tesseract language data is missing**

Check installed languages:

```bash
tesseract --list-langs
```

Install the required language package:

```bash
sudo apt install tesseract-ocr-eng
```

For Bengali:

```bash
sudo apt install tesseract-ocr-ben
```

**OCR output contains incorrect text**

Possible causes include:

* Low-resolution scans.
* Blurred pages.
* Skewed images.
* Incorrect language selection.
* Complex tables or layouts.
* Handwriting.
* Poor contrast.

Try deskewing and selecting the correct OCR language:

```bash
ocrmypdf -l eng --deskew input.pdf output.pdf
```

**Compressed PDF is larger than the original**

The source PDF may already contain optimized images and compressed objects.

Try a different Ghostscript profile or compare OCRmyPDF optimization levels.

**PDF output has reduced image quality**

Use a less aggressive Ghostscript profile, increase image resolution, or reduce JPEG compression.

Always compare representative pages before processing large collections.

**PDF contains unsupported features**

Some PDFs include digital signatures, forms, annotations, embedded files, transparency, or specialized structures that may not survive rewriting unchanged.

Keep the original file and validate important features after processing.

# 🗁 Important Considerations

* Ghostscript rewrites PDF content and may change metadata, document structure, or interactive features.
* OCRmyPDF adds searchable text but cannot guarantee perfect recognition.
* OCR quality depends heavily on the original scan.
* Compression does not always reduce file size.
* JPEG compression is lossy and may introduce artifacts.
* Avoid processing digitally signed PDFs when the signature must remain valid; rewriting the file generally invalidates existing signatures.
* Password-protected PDFs may require additional handling.
* Keep original copies of important documents.
* Test the output before deleting or archiving the source.

# 🗁 Practical Labs

**Lab: Install PDF tools**

1. Install Ghostscript.
2. Install OCRmyPDF.
3. Install Tesseract.
4. Install Poppler utilities.
5. Verify all tool versions.

**Lab: Compress a PDF**

1. Select a PDF containing images.
2. Inspect its metadata and file size.
3. Compress it using `/screen`.
4. Compress it again using `/ebook`.
5. Compare the resulting file sizes.
6. Inspect image and text quality.

**Lab: Make a scanned PDF searchable**

1. Select a scanned document.
2. Identify the language used in the document.
3. Install the corresponding Tesseract language data.
4. Run OCRmyPDF.
5. Extract the resulting text using `pdftotext`.
6. Search for a word or phrase.
7. Verify the recognized text against the original pages.

**Lab: Automate PDF processing**

1. Create a directory containing multiple PDFs.
2. Write a Bash script to process each file.
3. Save output files in a separate directory.
4. Record original and output file sizes.
5. Validate the generated PDFs.
6. Review the results.

# 🗁 Knowledge Check

1. What is the primary difference between Ghostscript and OCRmyPDF?
2. What does the Ghostscript `/ebook` profile do?
3. Which option specifies the Ghostscript output filename?
4. What is the purpose of Tesseract?
5. How do you specify multiple OCR languages?
6. What does `--deskew` do?
7. What is the difference between `--clean` and `--clean-final`?
8. How can you extract searchable text from a PDF?
9. How do you calculate PDF size reduction?
10. Why should the original PDF be preserved during compression?

# 🗁 Key Takeaways

* Ghostscript is useful for PDF rewriting, image downsampling, and compression.
* OCRmyPDF creates searchable PDFs by adding recognized text layers.
* Tesseract provides the OCR engine used by OCRmyPDF.
* Poppler utilities help inspect PDFs and extract text.
* Compression quality depends on the source document and selected processing options.
* Batch processing can automate document optimization.
* PDF validation should include structural checks, text extraction, and visual inspection.
* Original documents should be preserved whenever document integrity matters.

# 🗁 Further Reading

* [Ghostscript Documentation](https://ghostscript.readthedocs.io/)
* [OCRmyPDF Documentation](https://ocrmypdf.readthedocs.io/)
* [OCRmyPDF GitHub Repository](https://github.com/ocrmypdf/OCRmyPDF)
* [Tesseract OCR Documentation](https://tesseract-ocr.github.io/)
* [Poppler Utilities](https://poppler.freedesktop.org/)
* [QPDF Documentation](https://qpdf.readthedocs.io/)
