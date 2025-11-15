# Corteza Repository Documentation

This directory contains comprehensive auto-generated documentation for the entire Corteza repository.

## Organization

### Main Files

- **index.md** - Root index with navigation to all folders
- **keywords.md** - Global A-Z keyword index
- **comprehensive_book.md** - Single comprehensive documentation book
- **manifest.json** - Generation metadata and statistics
- **verification_report.md** - File processing report and errors

### Folder Structure

Each folder in the repository has corresponding documentation:

- **index.md** - List of files and subfolders
- **doc.md** - Narrative documentation about the folder's purpose
- **sub.md** - Keyword index for files in this folder

### File Documentation

Each file has two documentation files:

- **{filename}_docs.md** - Full documentation including source, analysis, and examples
- **{filename}_kw.md** - Extracted keywords and identifiers

## How to Use

1. **Browse by Topic**: Start at `index.md` and navigate folders
2. **Search Keywords**: Use `keywords.md` to find specific terms
3. **Read Sequentially**: Open `comprehensive_book.md` for linear reading
4. **Verify Coverage**: Check `verification_report.md` for completeness

## Regeneration

To regenerate or update the documentation:

```bash
python3 repo_book_gen.py
```

The process is deterministic - same repo state produces same documentation.

## Statistics

See `manifest.json` for detailed generation statistics including:
- Total files processed
- Documentation files created
- Total bytes written
- Error counts

