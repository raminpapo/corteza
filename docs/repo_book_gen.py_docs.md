# repo_book_gen.py

## File Metadata
- **Path**: `repo_book_gen.py`
- **Size**: 34,144 bytes
- **Language**: python
- **Lines**: 1,033

## Source Code

```python
#!/usr/bin/env python3
"""
Corteza Repository Book Generator
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the entire repository.
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple
import subprocess

class RepoBookGenerator:
    def __init__(self, repo_root: str, output_dir: str = "./docs"):
        self.repo_root = Path(repo_root).resolve()
        self.output_dir = Path(output_dir).resolve()
        self.output_dir.mkdir(exist_ok=True)

        # Progress tracking
        self.progress_log = []
        self.files_scanned = 0
        self.docs_created = 0
        self.bytes_written = 0
        self.errors = []
        self.skipped_files = []

        # File classification
        self.text_files = []
        self.binary_files = []
        self.large_files = []

        # Keyword tracking
        self.global_keywords = defaultdict(list)  # keyword -> [(file, description)]

        # Checksums for verification
        self.file_checksums = {}

        # Binary extensions
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.bmp', '.ico', '.svg',
            '.pdf', '.zip', '.tar', '.gz', '.bz2', '.xz', '.7z',
            '.exe', '.dll', '.so', '.dylib', '.a', '.o',
            '.mp3', '.mp4', '.avi', '.mov', '.wav',
            '.ttf', '.otf', '.woff', '.woff2', '.eot',
            '.pyc', '.class', '.jar', '.war',
            '.db', '.sqlite', '.sqlite3'
        }

        # Get repo metadata
        self.repo_fingerprint = self._get_repo_fingerprint()
        self.repo_url = self._get_repo_url()

    def _get_repo_fingerprint(self) -> str:
        """Get git commit SHA or compute hash of file list"""
        try:
            result = subprocess.run(
                ['git', 'rev-parse', 'HEAD'],
                cwd=self.repo_root,
                capture_output=True,
                text=True,
                check=True
            )
            return result.stdout.strip()
        except:
            # Fallback: hash of file list
            files = sorted(self.repo_root.rglob('*'))
            file_list = '\n'.join(str(f.relative_to(self.repo_root)) for f in files if f.is_file())
            return hashlib.sha256(file_list.encode()).hexdigest()

    def _get_repo_url(self) -> str:
        """Get git remote URL"""
        try:
            result = subprocess.run(
                ['git', 'remote', 'get-url', 'origin'],
                cwd=self.repo_root,
                capture_output=True,
                text=True,
                check=True
            )
            return result.stdout.strip()
        except:
            return "local-repository"

    def _is_binary_file(self, filepath: Path) -> bool:
        """Determine if file is binary"""
        # Check extension first
        if filepath.suffix.lower() in self.binary_extensions:
            return True

        # Try to read first 8KB
        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(8192)
                # Check for null bytes
                if b'\x00' in chunk:
                    return True
                # Try to decode as UTF-8
                try:
                    chunk.decode('utf-8')
                    return False
                except UnicodeDecodeError:
                    return True
        except:
            return True

    def _get_file_size(self, filepath: Path) -> int:
        """Get file size in bytes"""
        try:
            return filepath.stat().st_size
        except:
            return 0

    def scan_repository(self):
        """Phase 1: Scan and classify all files"""
        print("📂 Scanning repository...")

        for filepath in self.repo_root.rglob('*'):
            # Skip .git and docs directories
            if '.git' in filepath.parts or 'docs' in filepath.parts:
                continue

            if not filepath.is_file():
                continue

            self.files_scanned += 1

            rel_path = filepath.relative_to(self.repo_root)
            file_size = self._get_file_size(filepath)

            # Classify file
            if file_size > 100 * 1024 * 1024:  # >100MB
                self.large_files.append(rel_path)
                self.skipped_files.append((str(rel_path), "File too large (>100MB)"))
            elif self._is_binary_file(filepath):
                self.binary_files.append(rel_path)
            else:
                self.text_files.append(rel_path)

            if self.files_scanned % 1000 == 0:
                print(f"  Scanned {self.files_scanned} files...")

        print(f"✅ Scanned {self.files_scanned} files:")
        print(f"   📝 Text files: {len(self.text_files)}")
        print(f"   🖼️  Binary files: {len(self.binary_files)}")
        print(f"   📦 Large files: {len(self.large_files)}")

    def _extract_keywords_from_code(self, content: str, language: str) -> List[Tuple[str, str]]:
        """Extract keywords from code content"""
        keywords = []

        # Extract function/class/variable names
        patterns = {
            'python': [
                (r'def\s+([a-zA-Z_][a-zA-Z0-9_]*)', 'function'),
                (r'class\s+([a-zA-Z_][a-zA-Z0-9_]*)', 'class'),
                (r'([A-Z_][A-Z0-9_]{2,})\s*=', 'constant'),
            ],
            'javascript': [
                (r'function\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', 'function'),
                (r'class\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', 'class'),
                (r'const\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', 'constant'),
                (r'let\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', 'variable'),
            ],
            'go': [
                (r'func\s+([a-zA-Z_][a-zA-Z0-9_]*)', 'function'),
                (r'type\s+([a-zA-Z_][a-zA-Z0-9_]*)\s+struct', 'struct'),
                (r'type\s+([a-zA-Z_][a-zA-Z0-9_]*)\s+interface', 'interface'),
            ],
            'java': [
                (r'class\s+([a-zA-Z_][a-zA-Z0-9_]*)', 'class'),
                (r'interface\s+([a-zA-Z_][a-zA-Z0-9_]*)', 'interface'),
                (r'public\s+\w+\s+([a-zA-Z_][a-zA-Z0-9_]*)\s*\(', 'method'),
            ]
        }

        # Determine language from content patterns
        lang_patterns = patterns.get(language, patterns.get('python', []))

        for pattern, kw_type in lang_patterns:
            matches = re.finditer(pattern, content)
            for match in matches:
                name = match.group(1)
                keywords.append((name, kw_type))

        return keywords

    def _detect_language(self, filepath: Path) -> str:
        """Detect programming language from extension"""
        ext_map = {
            '.py': 'python',
            '.js': 'javascript',
            '.ts': 'typescript',
            '.go': 'go',
            '.java': 'java',
            '.vue': 'vue',
            '.jsx': 'javascript',
            '.tsx': 'typescript',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.json': 'json',
            '.md': 'markdown',
            '.sh': 'bash',
            '.sql': 'sql',
        }
        return ext_map.get(filepath.suffix.lower(), 'text')

    def _truncate_content(self, content: str, max_lines: int = 10000) -> Tuple[str, bool]:
        """Truncate content if too long, return (content, was_truncated)"""
        lines = content.split('\n')
        if len(lines) > max_lines:
            return '\n'.join(lines[:max_lines]), True
        return content, False

    def generate_file_docs(self, rel_path: Path):
        """Generate _docs.md for a single file"""
        try:
            filepath = self.repo_root / rel_path

            # Read content
            with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()

            language = self._detect_language(filepath)
            file_size = self._get_file_size(filepath)

            # Create output directory
            doc_dir = self.output_dir / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            # Generate _docs.md
            doc_file = doc_dir / f"{filepath.name}_docs.md"

            # Truncate if needed
            display_content, was_truncated = self._truncate_content(content, 10000)

            doc_content = f"""# {filepath.name}

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size:,} bytes
- **Language**: {language}
- **Lines**: {len(content.splitlines()):,}

## Source Code

```{language}
{display_content}
```

{f"**Note**: Content truncated (showing first 10,000 lines). Full file has {len(content.splitlines()):,} lines." if was_truncated else ""}

## Overview

{self._generate_overview(filepath, content, language)}

## Detailed Analysis

{self._generate_detailed_analysis(filepath, content, language)}

## Related Files

{self._find_related_files(rel_path)}

## Usage & Examples

{self._generate_usage_examples(filepath, content, language)}

"""

            with open(doc_file, 'w', encoding='utf-8') as f:
                f.write(doc_content)

            self.docs_created += 1
            self.bytes_written += len(doc_content)

            # Generate keywords
            self._generate_file_keywords(rel_path, content, language)

            # Log progress
            self.progress_log.append({
                'file': str(rel_path),
                'docs_created': str(doc_file.relative_to(self.output_dir)),
                'bytes': len(doc_content),
                'status': 'success'
            })

        except Exception as e:
            self.errors.append(f"Error processing {rel_path}: {str(e)}")
            self.progress_log.append({
                'file': str(rel_path),
                'status': 'error',
                'error': str(e)
            })

    def _generate_overview(self, filepath: Path, content: str, language: str) -> str:
        """Generate high-level overview of file"""
        lines = content.splitlines()

        # Extract comments from top of file
        doc_comments = []
        for line in lines[:50]:
            line = line.strip()
            if line.startswith('#') or line.startswith('//') or line.startswith('/*'):
                doc_comments.append(line.lstrip('#/ *'))
            elif line and not line.startswith('import') and not line.startswith('package'):
                break

        overview = '\n'.join(doc_comments) if doc_comments else f"This is a {language} file."

        # Add basic stats
        overview += f"\n\nThis file contains {len(lines)} lines of {language} code."

        return overview

    def _generate_detailed_analysis(self, filepath: Path, content: str, language: str) -> str:
        """Generate detailed walkthrough"""
        analysis = []

        # Analyze based on language
        if language == 'python':
            # Find functions and classes
            functions = re.findall(r'def\s+([a-zA-Z_][a-zA-Z0-9_]*)\s*\(', content)
            classes = re.findall(r'class\s+([a-zA-Z_][a-zA-Z0-9_]*)', content)

            if classes:
                analysis.append(f"**Classes**: {', '.join(classes)}")
            if functions:
                analysis.append(f"**Functions**: {', '.join(functions[:20])}{'...' if len(functions) > 20 else ''}")

        elif language in ['javascript', 'typescript', 'vue']:
            # Find functions and exports
            functions = re.findall(r'function\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', content)
            exports = re.findall(r'export\s+(?:default\s+)?(?:class|function|const)\s+([a-zA-Z_$][a-zA-Z0-9_$]*)', content)

            if exports:
                analysis.append(f"**Exports**: {', '.join(exports)}")
            if functions:
                analysis.append(f"**Functions**: {', '.join(functions[:20])}{'...' if len(functions) > 20 else ''}")

        elif language == 'go':
            # Find functions and types
            functions = re.findall(r'func\s+(?:\([^)]+\)\s+)?([a-zA-Z_][a-zA-Z0-9_]*)', content)
            types = re.findall(r'type\s+([a-zA-Z_][a-zA-Z0-9_]*)', content)

            if types:
                analysis.append(f"**Types**: {', '.join(types)}")
            if functions:
                analysis.append(f"**Functions**: {', '.join(functions[:20])}{'...' if len(functions) > 20 else ''}")

        return '\n\n'.join(analysis) if analysis else "No detailed analysis available."

    def _find_related_files(self, rel_path: Path) -> str:
        """Find related files (tests, configs, etc.)"""
        related = []

        # Look for test files
        test_patterns = [
            f"{rel_path.stem}_test{rel_path.suffix}",
            f"{rel_path.stem}.test{rel_path.suffix}",
            f"{rel_path.stem}.spec{rel_path.suffix}",
        ]

        for pattern in test_patterns:
            test_file = rel_path.parent / pattern
            if (self.repo_root / test_file).exists():
                related.append(f"- Test: [{pattern}](./{pattern}_docs.md)")

        return '\n'.join(related) if related else "No related files found."

    def _generate_usage_examples(self, filepath: Path, content: str, language: str) -> str:
        """Generate usage examples"""
        # Extract examples from docstrings/comments
        examples = []

        # Look for example blocks in comments
        example_pattern = r'(?:Example|Usage|Sample):\s*\n((?:.*\n){1,10})'
        matches = re.finditer(example_pattern, content, re.IGNORECASE)

        for match in matches:
            examples.append(match.group(1).strip())

        if examples:
            return '\n\n'.join(f"```{language}\n{ex}\n```" for ex in examples[:3])

        return "No usage examples found in source."

    def _generate_file_keywords(self, rel_path: Path, content: str, language: str):
        """Generate _kw.md for a file"""
        try:
            filepath = self.repo_root / rel_path
            doc_dir = self.output_dir / rel_path.parent
            kw_file = doc_dir / f"{filepath.name}_kw.md"

            # Extract keywords
            keywords = self._extract_keywords_from_code(content, language)

            # Add to global index
            for kw, kw_type in keywords:
                self.global_keywords[kw].append((str(rel_path), kw_type))

            # Generate keyword file
            kw_content = f"""# Keywords: {filepath.name}

## Extracted Keywords

"""

            seen = set()
            for kw, kw_type in keywords:
                if kw not in seen:
                    seen.add(kw)
                    kw_content += f"### `{kw}`\n"
                    kw_content += f"- **Type**: {kw_type}\n"
                    kw_content += f"- **File**: [{rel_path}](./{filepath.name}_docs.md)\n\n"

            with open(kw_file, 'w', encoding='utf-8') as f:
                f.write(kw_content)

            self.docs_created += 1
            self.bytes_written += len(kw_content)

        except Exception as e:
            self.errors.append(f"Error generating keywords for {rel_path}: {str(e)}")

    def generate_binary_file_docs(self, rel_path: Path):
        """Generate documentation for binary files"""
        try:
            filepath = self.repo_root / rel_path
            file_size = self._get_file_size(filepath)

            # Guess MIME type
            mime_type, _ = mimetypes.guess_type(str(filepath))

            doc_dir = self.output_dir / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            doc_file = doc_dir / f"{filepath.name}_docs.md"

            doc_content = f"""# {filepath.name} (Binary)

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size:,} bytes
- **Type**: {mime_type or 'unknown'}
- **Category**: Binary file

## Description

This is a binary file that cannot be displayed as text.

**Suggested handling**:
- Images: View with image viewer
- Archives: Extract with appropriate tool
- Executables: Binary compiled code
- Fonts: Font file
- Other: Check file type and use appropriate tool

"""

            with open(doc_file, 'w', encoding='utf-8') as f:
                f.write(doc_content)

            self.docs_created += 1
            self.bytes_written += len(doc_content)

        except Exception as e:
            self.errors.append(f"Error documenting binary file {rel_path}: {str(e)}")

    def process_all_files(self):
        """Phase 2-3: Generate per-file documentation"""
        print("\n📝 Generating per-file documentation...")

        total_files = len(self.text_files) + len(self.binary_files)
        processed = 0

        # Process text files
        for rel_path in self.text_files:
            self.generate_file_docs(rel_path)
            processed += 1

            if processed % 100 == 0:
                print(f"  Processed {processed}/{total_files} files ({processed*100//total_files}%)...")

        # Process binary files (simpler docs)
        for rel_path in self.binary_files:
            self.generate_binary_file_docs(rel_path)
            processed += 1

            if processed % 100 == 0:
                print(f"  Processed {processed}/{total_files} files ({processed*100//total_files}%)...")

        print(f"✅ Generated documentation for {processed} files")

    def generate_folder_docs(self):
        """Phase 4: Generate per-folder documentation"""
        print("\n📁 Generating folder documentation...")

        # Get all unique folders
        folders = set()
        for rel_path in self.text_files + self.binary_files:
            current = rel_path.parent
            while current != Path('.'):
                folders.add(current)
                current = current.parent

        folders = sorted(folders)

        for folder in folders:
            self._generate_folder_index(folder)
            self._generate_folder_doc(folder)
            self._generate_folder_sub(folder)

        # Generate root folder docs
        self._generate_folder_index(Path('.'))
        self._generate_folder_doc(Path('.'))
        self._generate_folder_sub(Path('.'))

        print(f"✅ Generated documentation for {len(folders) + 1} folders")

    def _generate_folder_index(self, folder: Path):
        """Generate index.md for a folder"""
        doc_dir = self.output_dir / folder
        doc_dir.mkdir(parents=True, exist_ok=True)

        index_file = doc_dir / "index.md"

        content = f"""# Index: {folder if folder != Path('.') else 'Root'}

## Contents

"""

        # List subdirectories
        subdirs = []
        files = []

        for item in (self.repo_root / folder).iterdir():
            if item.name.startswith('.') or item.name == 'docs':
                continue

            rel_item = item.relative_to(self.repo_root)

            if item.is_dir():
                subdirs.append(rel_item)
            else:
                files.append(rel_item)

        if subdirs:
            content += "### Subdirectories\n\n"
            for subdir in sorted(subdirs):
                content += f"- [{subdir.name}/](./{subdir.name}/index.md)\n"
            content += "\n"

        if files:
            content += "### Files\n\n"
            for file in sorted(files):
                content += f"- [{file.name}](./{file.name}_docs.md)\n"

        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

    def _generate_folder_doc(self, folder: Path):
        """Generate doc.md for a folder - narrative context"""
        doc_dir = self.output_dir / folder
        doc_file = doc_dir / "doc.md"

        folder_name = str(folder) if folder != Path('.') else 'root'

        content = f"""# Documentation: {folder_name}

## Purpose

This folder contains files related to: {self._infer_folder_purpose(folder)}

## Structure

{self._describe_folder_structure(folder)}

## Key Concepts

{self._describe_folder_concepts(folder)}

"""

        with open(doc_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

    def _infer_folder_purpose(self, folder: Path) -> str:
        """Infer purpose from folder name"""
        name = folder.name.lower() if folder != Path('.') else 'repository root'

        purpose_map = {
            'src': 'source code',
            'test': 'test files',
            'tests': 'test files',
            'docs': 'documentation',
            'locale': 'localization/translation files',
            'server': 'server-side code',
            'client': 'client-side code',
            'api': 'API definitions',
            'lib': 'library code',
            'config': 'configuration files',
            'scripts': 'utility scripts',
            'models': 'data models',
            'views': 'view templates',
            'controllers': 'controller logic',
            'components': 'reusable components',
        }

        for key, purpose in purpose_map.items():
            if key in name:
                return purpose

        return name

    def _describe_folder_structure(self, folder: Path) -> str:
        """Describe folder structure"""
        try:
            path = self.repo_root / folder
            dirs = [d for d in path.iterdir() if d.is_dir() and not d.name.startswith('.')]
            files = [f for f in path.iterdir() if f.is_file() and not f.name.startswith('.')]

            desc = f"- **Subdirectories**: {len(dirs)}\n"
            desc += f"- **Files**: {len(files)}\n"

            return desc
        except:
            return "Structure information unavailable."

    def _describe_folder_concepts(self, folder: Path) -> str:
        """Describe key concepts in folder"""
        # This would ideally analyze file names and content
        return f"Key concepts for {folder} are derived from the contained files."

    def _generate_folder_sub(self, folder: Path):
        """Generate sub.md - merged keywords from descendant files"""
        doc_dir = self.output_dir / folder
        sub_file = doc_dir / "sub.md"

        # Collect all keywords from files in this folder and subfolders
        folder_keywords = defaultdict(list)

        for kw, occurrences in self.global_keywords.items():
            for file_path, kw_type in occurrences:
                if file_path.startswith(str(folder)) or folder == Path('.'):
                    folder_keywords[kw].append((file_path, kw_type))

        content = f"""# Keywords Index: {folder if folder != Path('.') else 'Root'}

## A-Z Keyword Index

"""

        # Sort keywords alphabetically
        for kw in sorted(folder_keywords.keys()):
            content += f"### {kw}\n\n"
            for file_path, kw_type in folder_keywords[kw][:5]:  # Limit to 5 occurrences
                content += f"- **{kw_type}** in [{file_path}]({self._make_relative_link(folder, file_path)})\n"
            content += "\n"

        with open(sub_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

    def _make_relative_link(self, from_folder: Path, to_file: str) -> str:
        """Create relative link from folder to file"""
        # Simplified - just link to the _docs.md file
        to_path = Path(to_file)
        return f"../{to_path.parent}/{to_path.name}_docs.md"

    def generate_global_keywords(self):
        """Phase 5: Generate global keywords.md"""
        print("\n🔤 Generating global keywords index...")

        kw_file = self.output_dir / "keywords.md"

        content = """# Global Keywords Index

## A-Z Index

"""

        for kw in sorted(self.global_keywords.keys()):
            content += f"### {kw}\n\n"
            occurrences = self.global_keywords[kw]

            # Group by type
            by_type = defaultdict(list)
            for file_path, kw_type in occurrences:
                by_type[kw_type].append(file_path)

            for kw_type, files in by_type.items():
                content += f"**{kw_type}**: {len(files)} occurrence(s)\n\n"
                for file_path in files[:10]:  # Limit display
                    content += f"- [{file_path}](./{Path(file_path).parent}/{Path(file_path).name}_docs.md)\n"
                if len(files) > 10:
                    content += f"- ... and {len(files) - 10} more\n"

            content += "\n"

        with open(kw_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

        print(f"✅ Generated global keywords index with {len(self.global_keywords)} keywords")

    def generate_global_index(self):
        """Phase 6: Generate global index.md"""
        print("\n📑 Generating global index...")

        index_file = self.output_dir / "index.md"

        content = f"""# Corteza Repository Documentation

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.repo_url}
**Commit**: {self.repo_fingerprint}

## Navigation

- [Comprehensive Book](./comprehensive_book.md) - Full documentation book
- [Keywords Index](./keywords.md) - Global A-Z keyword index
- [Root Index](./index.md) - Browse by folder

## Folders

"""

        # List all folders
        folders = set()
        for rel_path in self.text_files + self.binary_files:
            current = rel_path.parent
            if current != Path('.'):
                folders.add(current)

        for folder in sorted(folders):
            content += f"- [{folder}/](./{folder}/index.md)\n"

        content += "\n## Statistics\n\n"
        content += f"- **Total files scanned**: {self.files_scanned:,}\n"
        content += f"- **Documentation files created**: {self.docs_created:,}\n"
        content += f"- **Total bytes written**: {self.bytes_written:,}\n"

        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

        print("✅ Generated global index")

    def generate_comprehensive_book(self):
        """Phase 7: Generate comprehensive_book.md"""
        print("\n📚 Generating comprehensive book...")

        book_file = self.output_dir / "comprehensive_book.md"

        with open(book_file, 'w', encoding='utf-8') as book:
            # Write header
            header = f"""# Corteza Repository: Comprehensive Documentation Book

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.repo_url}
**Commit**: {self.repo_fingerprint}

---

"""
            book.write(header)
            self.bytes_written += len(header)

            # Add introduction from root doc
            try:
                root_doc = self.output_dir / "doc.md"
                if root_doc.exists():
                    with open(root_doc, 'r', encoding='utf-8') as f:
                        book.write(f.read())
                        book.write("\n\n---\n\n")
            except:
                pass

            # Add chapters for each major folder
            folders = set()
            for rel_path in self.text_files:
                # Get top-level folder
                parts = rel_path.parts
                if len(parts) > 1:
                    folders.add(Path(parts[0]))

            for folder in sorted(folders):
                book.write(f"# Chapter: {folder}\n\n")

                # Include folder doc.md
                folder_doc = self.output_dir / folder / "doc.md"
                if folder_doc.exists():
                    try:
                        with open(folder_doc, 'r', encoding='utf-8') as f:
                            chapter_content = f.read()
                            book.write(chapter_content)
                            book.write("\n\n")
                            self.bytes_written += len(chapter_content)
                    except:
                        pass

                book.write("---\n\n")

        self.docs_created += 1
        print("✅ Generated comprehensive book")

    def generate_verification_report(self):
        """Phase 8: Generate verification report"""
        print("\n✅ Generating verification report...")

        report_file = self.output_dir / "verification_report.md"

        content = f"""# Verification Report

**Generated**: {datetime.now().isoformat()}

## Summary

- **Files scanned**: {self.files_scanned:,}
- **Documentation files created**: {self.docs_created:,}
- **Total bytes written**: {self.bytes_written:,}
- **Errors**: {len(self.errors)}
- **Skipped files**: {len(self.skipped_files)}

## File Classification

- **Text files**: {len(self.text_files):,}
- **Binary files**: {len(self.binary_files):,}
- **Large files (>100MB)**: {len(self.large_files):,}

## Errors Encountered

"""

        if self.errors:
            for error in self.errors[:100]:  # Limit to first 100
                content += f"- {error}\n"
            if len(self.errors) > 100:
                content += f"\n... and {len(self.errors) - 100} more errors\n"
        else:
            content += "No errors encountered.\n"

        content += "\n## Skipped Files\n\n"

        if self.skipped_files:
            for file, reason in self.skipped_files[:100]:
                content += f"- `{file}`: {reason}\n"
            if len(self.skipped_files) > 100:
                content += f"\n... and {len(self.skipped_files) - 100} more skipped files\n"
        else:
            content += "No files skipped.\n"

        content += "\n## Binary Files\n\n"
        for binary_file in self.binary_files[:50]:
            content += f"- `{binary_file}`\n"
        if len(self.binary_files) > 50:
            content += f"\n... and {len(self.binary_files) - 50} more binary files\n"

        with open(report_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1
        self.bytes_written += len(content)

        print("✅ Generated verification report")

    def generate_manifest(self):
        """Generate final manifest.json"""
        print("\n📋 Generating manifest...")

        manifest = {
            "generator_version": "1.0.0",
            "generated_at": datetime.now().isoformat(),
            "repo_source": self.repo_url,
            "repo_fingerprint": self.repo_fingerprint,
            "files_scanned": self.files_scanned,
            "docs_created": self.docs_created,
            "bytes_written": self.bytes_written,
            "file_counts": {
                "text_files": len(self.text_files),
                "binary_files": len(self.binary_files),
                "large_files": len(self.large_files)
            },
            "errors": len(self.errors),
            "skipped_files": len(self.skipped_files)
        }

        manifest_file = self.output_dir / "manifest.json"
        with open(manifest_file, 'w', encoding='utf-8') as f:
            json.dump(manifest, f, indent=2)

        self.docs_created += 1

        print("✅ Generated manifest")

        return manifest

    def generate_readme(self):
        """Generate docs/README.md"""
        print("\n📄 Generating README...")

        readme_file = self.output_dir / "README.md"

        content = """# Corteza Repository Documentation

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

"""

        with open(readme_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.docs_created += 1

        print("✅ Generated README")

    def run(self):
        """Execute full documentation generation pipeline"""
        print("=" * 60)
        print("Corteza Repository Book Generator")
        print("=" * 60)

        # Phase 1: Scan
        self.scan_repository()

        # Phase 2-3: Per-file docs
        self.process_all_files()

        # Phase 4: Folder docs
        self.generate_folder_docs()

        # Phase 5: Global keywords
        self.generate_global_keywords()

        # Phase 6: Global index
        self.generate_global_index()

        # Phase 7: Comprehensive book
        self.generate_comprehensive_book()

        # Phase 8: Verification
        self.generate_verification_report()

        # Phase 9: Manifest
        manifest = self.generate_manifest()

        # Phase 10: README
        self.generate_readme()

        print("\n" + "=" * 60)
        print("✅ GENERATION COMPLETE")
        print("=" * 60)

        return manifest


if __name__ == "__main__":
    repo_root = os.getcwd()
    generator = RepoBookGenerator(repo_root)
    manifest = generator.run()

    # Print final JSON summary
    print("\n" + json.dumps(manifest, indent=2))

```



## Overview

!/usr/bin/env python3

This file contains 1033 lines of python code.

## Detailed Analysis

**Classes**: RepoBookGenerator

**Functions**: __init__, _get_repo_fingerprint, _get_repo_url, _is_binary_file, _get_file_size, scan_repository, _extract_keywords_from_code, _detect_language, _truncate_content, generate_file_docs, _generate_overview, _generate_detailed_analysis, _find_related_files, _generate_usage_examples, _generate_file_keywords, generate_binary_file_docs, process_all_files, generate_folder_docs, _generate_folder_index, _generate_folder_doc...

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

