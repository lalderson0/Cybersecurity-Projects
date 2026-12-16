# Digital file recovery | Evaluating carved files

**Project 05 · Kali Linux · Scalpel file carving lab**

## Investigation question

What could I verify from the recovery output? I found 2,068 distinct spreadsheet paths and reviewed a keyword match in a recovered PDF. The most important result was the context of that match. It appeared in a reference to another publication.

## Spreadsheet inventory

I used `head -20` to inspect the first entries and `wc -l` to count lines in the saved list. The first 20 entries all ended in XLSX. Checking the full inventory revealed a second format that the sample missed.

| Filename extension | Distinct paths |
| --- | ---: |
| .xlsx | 2,059 |
| .xls | 9 |
| **Total** | **2,068** |

The inventory contained no repeated paths. Different paths can still contain identical data, and a filename extension alone cannot establish that a workbook opens correctly.

### Reproduce the inventory check

From a directory containing a copy of the text list, these commands count distinct paths and group them by extension. They do not open the recovered files.

```bash
sort -u "Task 6 excel_files.txt" | wc -l
sort -u "Task 6 excel_files.txt" | awk -F. '{print $NF}' | sort | uniq -c
```

## Keyword review

| Artifact | Observation | Assessment |
| --- | --- | --- |
| Recovered PDF | The 114-page document was RFC 2616, an HTTP specification. The extracted text contained one case-insensitive match for “NCSA” on page 98, in reference 26. | The term was part of a cited web address. That explains the hit without establishing a connection to the training scenario. |
| Image copy | The image visibly displayed the lab marker “NCSA Evidence.” | I would prioritize the image for review. Its label alone cannot establish who created it or where it originated. |

## Evidence handling and limits

This review used the saved inventory, terminal and viewer screenshots, a PDF and an image copy. The source disk image, carving audit log and original hashes were unavailable for this review. I could verify the submitted artifacts but could not independently reproduce the carving run or establish whether the files had been deleted.

For a follow-up, I would preserve the source, verify a working copy against its recorded hash and retain the carving log with source offsets. I would validate workbook structure on copies, compare hashes for duplicate content and report readable, partial and invalid files separately.

## Lesson learned

Sampling helped me understand the output quickly, but it missed nine XLS entries. Reviewing the whole list improved the count. Reading the surrounding citation changed how I interpreted the PDF hit. Both checks mattered before reporting a conclusion.
