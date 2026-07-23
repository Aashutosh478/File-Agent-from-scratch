Downloads Organizer Agent
=========================
An end-to-end agent that cleans up a messy Downloads folder:

  1. SCAN       - inventories every file (name, type, size, dates, content preview)
  2. CATEGORIZE - uses the Magica API (LLM node) to decide the best category
  3. RENAME     - asks the LLM for a clean, descriptive, kebab-case filename
  4. MOVE       - relocates files into category folders (with undo log)
  5. SUMMARIZE  - writes a Markdown + JSON report of everything it did

Intelligence (categorization, renaming, summary prose) is delegated to the
Magica public REST API.