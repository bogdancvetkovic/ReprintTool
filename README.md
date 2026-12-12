# ReprintTool

A small Windows desktop tool that finds specific pages in large PDF files by a unique number (or whole files by name) and merges them into a single PDF, ready to be reprinted.

## Why

When a printer damages a few pages out of thousands, the pages have to be found, extracted and merged by hand: search every large PDF for each number, extract the page, then combine them in another program. ReprintTool does this in one step across as many files as needed.

## How it works

1. Drag PDF files or a folder into the window (or use the buttons).
2. Type the numbers to find, separated by commas, spaces or new lines.
3. Choose which pages to extract (see below).
4. Click **Napravi reprint** ("Create reprint").
5. The tool searches every file, lists which page was found where, and saves one merged PDF to the Desktop.

Numbers that are not found are reported, and pages in the output follow the order in which the numbers were entered.

## Page modes

Some jobs are printed double-sided, so the unique number can be on the front or the back of a sheet. A dropdown controls which pages are extracted:

- **Only the found page** (default)
- **Found page + next page**: the number is on the front side
- **Previous page + found page**: the number is on the back side

If the neighbouring page does not exist (for example the first or last page of a file), it is skipped and a warning is shown.

## Search by file name

Tick **Pretraga po nazivu fajla** to search by file name instead of page content. Point the tool at a folder, enter the file names (with or without `.pdf`), and the matching files are merged into one PDF. Only the file list is read, so it stays fast even with tens of thousands of files in the folder.

## Features

- Searches multiple large PDFs in one run
- Matches whole numbers only (a search for `1234` will not match `51234`)
- Single page, page with its next page, or previous page with the found page
- Search by file name for folders with thousands of single-document PDFs
- Merged output saved to the Desktop with a timestamp, so nothing gets overwritten
- Single `.exe`, no installation needed

## Build from source

Requires the .NET 10 SDK on Windows.

```
dotnet run
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

## Built with

- C# / .NET 10, Windows Forms
- [PdfPig](https://github.com/UglyToad/PdfPig) for reading and merging PDF pages