# Inverted Search

A C-based search engine tool that indexes multiple text files into a Hash Table to allow for high-speed word lookups across documents.

---

## Features

- Index Files: Reads multiple .txt files and maps every unique word to its occurrences.

- Search: Instantly find which files contain a specific word and how many times it appears in each.

- Database Backup: Save your indexed data to a file and reload it later (Update) without re-scanning all text files.

- Display: View the complete structure of the indexed database.

- Data Structure
The project uses a Hash Table (size 27) where each bucket points to a Main Node (representing a unique word). Each Main Node then links to a list of Sub Nodes (representing the files containing that word).

---

## File Structure
- inverted_search.h - Contains all structures and function prototypes.

- main.c - The menu-driven interface for the user.

- file_validation.c - Handles input file checking.

- hash_table.c - Implements the indexing logic.

- create_db.c / display.c / search.c - Core database operations.

- save_db.c / update_db.c - Backup and restore operations.

- Makefile - Script to automate compilation.

---

## How to Run

## Compilation

```Bash

make
```

---

## Execution

```Bash

./a.out file1.txt file2.txt file3.txt

```

---

## Usage

1. Create Database: Scan the files and build the index.

2. Display Database: See the word-to-file mapping.

3. Search Database: Search for a specific word.

4. Save Database: Export the index to a file (e.g., backup.txt).

5. Update Database: Load data from a previously saved backup file.

6. Exit: Close the program.


