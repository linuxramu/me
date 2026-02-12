# Resume Files

This folder contains HTML versions of Ramu Gurrapu's resume that can be viewed in a browser and printed/saved as PDF.

## Files

1. **single-page-resume.html** - Concise one-page resume with photo
2. **full-resume.html** - Comprehensive multi-page resume with detailed experience

## How to Convert to PDF

### Method 1: Using Browser (Recommended)
1. Open the HTML file in Chrome, Firefox, or Edge
2. Press `Ctrl+P` (Windows/Linux) or `Cmd+P` (Mac)
3. Select "Save as PDF" as the destination
4. Adjust margins if needed (recommended: Default or Minimum)
5. Click "Save"

### Method 2: Using Online Tools
- Upload the HTML file to services like:
  - https://www.html2pdf.com/
  - https://pdfcrowd.com/
  - https://www.sejda.com/html-to-pdf

### Method 3: Using Command Line (wkhtmltopdf)
```bash
# Install wkhtmltopdf first
# On Mac: brew install wkhtmltopdf
# On Ubuntu: sudo apt-get install wkhtmltopdf

# Convert to PDF
wkhtmltopdf single-page-resume.html single-page-resume.pdf
wkhtmltopdf full-resume.html full-resume.pdf
```

## Features

- Professional formatting with proper typography
- Includes profile photo
- Color-coded sections for easy reading
- Print-optimized layout
- All certifications and experience included
- Contact information and links

## Notes

- The HTML files reference the profile photo from `../assets/img/profile/photo1.jpg`
- Make sure the photo exists for proper display
- Both files are designed to print well on A4 or Letter size paper
