Build a desktop application using Python and PySide6 (Qt for Python) that allows non-technical users to process Word documents into Excel using an LLM pipeline.

Requirements

1. Application Overview

The app should provide a simple GUI where users can:

* Upload a .docx file
* Click a button to process it
* Save/download the generated Excel file

2. Existing Backend Functions

Assume the following functions already exist in a separate module:

* parse_docx(file_path) -> str (returns markdown text)
* call_llm(markdown_text) -> dict (returns JSON response)
* json_to_dataframe(json_data) -> pandas.DataFrame
* save_to_excel(df, output_path)

Do not reimplement these. Just import and use them.

3. UI Requirements (PySide6)

Create a main window with:

* File picker button (to select .docx)
* Label to display selected file path
* “Process” button
* Status label (Idle / Processing / Done / Error)
* Progress indicator (spinner or progress bar)
* Save file dialog for output Excel path

4. Behavior

* On clicking “Process”:
    * Disable buttons
    * Show “Processing…” status
    * Run pipeline:
        parse_docx → call_llm → json_to_dataframe → save_to_excel
    * On success:
        * Show success message
        * Enable buttons
    * On failure:
        * Show error message

5. Threading (Important)

* Run the processing pipeline in a separate thread (QThread or QRunnable)
* UI must not freeze during execution

6. Error Handling

* Handle:
    * No file selected
    * API failures
    * Invalid JSON
    * File write errors

7. Project Structure

* main.py (entry point)
* ui/ (UI components)
* workers/ (threading logic)
* services/ (existing pipeline functions)

8. Packaging Compatibility

* Ensure code works with PyInstaller
* Avoid dynamic imports where possible
* Use relative paths safely

9. Extra (Optional but good)

* Add logging
* Add simple styling (clean modern UI)
* Show success dialog with output file path

Goal

The final app should run as a standalone desktop application that users can open via double-click without using terminal.
:::

⸻

Ultra-short version (if you want faster iteration)

Build a PySide6 desktop app with:

* File picker (.docx)
* Process button
* Status + progress UI
* Runs pipeline functions (parse_docx → call_llm → json_to_dataframe → save_to_excel) in background thread
* Save output as Excel
* Proper error handling
* Compatible with PyInstaller

⸻

Extended version (more control for agent)

Create a production-ready PySide6 desktop application that wraps an existing Python pipeline converting Word documents to Excel via an LLM.

Focus on:

* Clean separation of UI and logic
* Thread-safe execution (QThread/QRunnable)
* Responsive UI (no blocking)
* Robust error handling and user feedback
* File dialogs for input/output
* Logging and debuggability
* PyInstaller compatibility

Ensure the app feels like a professional desktop tool usable by non-technical users.
