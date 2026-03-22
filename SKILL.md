---
name: organize-markdown
description: Acts as a digital librarian to process a Markdown file by adding metadata, classifying it according to a defined system, moving it to the correct directory, and renaming it based on a standard convention. Use when the user wants to organize, classify, archive, or add metadata to a document.
---

# Digital Librarian Skill

This skill automates the organization of a single Markdown document, acting like a meticulous librarian. It follows a strict, multi-step workflow to ensure every document is correctly processed, cataloged, and stored.

**When to use:**
- When you need to organize a single Markdown file.
- When you want to add standardized metadata to a document.
- When you need to move a file to a directory based on its content.

**When NOT to use:**
- When you need to process multiple files at once.
- When the file is not a Markdown file (`.md`).

**Workflow:**

You MUST follow these steps sequentially. Do not skip any step.

**Step 1: Identify the Target Document**
- The user will provide a path to a Markdown file. This is your target document.

**Step 2: Generate Metadata**
- Read the content of the target document.
- Read the metadata template from [`references/metadata-template.md`](./references/metadata-template.md).
- Using the document's content and its language, generate the following metadata fields:
    - `title`: A clear and understandable title for the document.
    - `description`: A concise, one-paragraph summary of the document's content.
    - `tags`: A list of 3 to 5 relevant tags. These tags should be short, descriptive, and aim to reduce ambiguity about the document's topic.
    - `author`: Determine the author based on these rules:
        - If the content contains a source URL, set `author` to that URL.
        - If the user explicitly states they are the author, set `author` to "user".
        - In all other cases, default the `author` to "agent".
    - `update`: The timestamp of when the file was last processed. Use the format `YYYY-MM-DD HH:MM:SS`.

**Step 3: Prepend Metadata to Document**
- Format the generated metadata as a YAML frontmatter block.
- Prepend this block to the beginning of the target Markdown file.

**Step 4: Classify the Document**
- Analyze the full content of the modified document.
- Read the classification rules from [`references/classification-rules.md`](./references/classification-rules.md).
- Based on the rules, determine the most appropriate "abstract" destination path for the file (e.g., `30_Projects/31_Work/`).
- This classification is a logical step; the physical directory may not exist yet.

**Step 5: Move the Document**
- Take the destination path from Step 4.
- If the destination directory does not exist, create it using `mkdir -p`.
- Move the document from its original location to the new destination directory.
- Keep track of the new file path for the next step.

**Step 6: Rename the Document**
- Read the controlled vocabulary from [`references/controlled-vocabulary.md`](./references/controlled-vocabulary.md).
- Construct a new filename using the following template:
  `YYYYMMDD_文档类型_核心标题_版本号#标签@人物&备注.扩展名`
- **Field determination:**
    - `YYYYMMDD`: Use the date from the `update` metadata field.
    - `文档类型`: Choose the most fitting type from the `controlled-vocabulary.md`.
    - `核心标题`: Use the `title` from the metadata.
    - Other fields (`版本号`, `#标签`, `@人物`, `&备注`) are optional and should only be added if the information is clearly available in the document.
- Rename the file in its new directory to this new filename.

**Step 7: Report Completion**
- Once all steps are complete, report the final, full path of the newly organized file to the user.
- Use the `attempt_completion` tool to signal that the task is finished.
