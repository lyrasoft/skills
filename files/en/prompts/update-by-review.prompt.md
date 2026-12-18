# Update Documents from Review Comments

Rewrite or update documents within the user's specified scope based on review feedback found in the documents.

The user marks each change request with `!review` and places the request in one of the following contexts:
- A code comment, including a single-line or multi-line comment, docblock, or comment block in any programming language
- A Markdown blockquote (`>`)

Examples:

```md
> !review Replace this paragraph with a short example of the retry flow.
```

```php
// > !review Rework the block below
```

Requirements:
- Find every `!review` block or comment in the specified scope. The scope may be a file or folder named by the user; if no scope is specified, use the currently open file.
- Treat the text in each review block as an instruction and apply it as written.
- Place each edit near its corresponding review block. If the instruction requires a document-wide change (for example, "standardize terminology"), scan the full document and apply it everywhere relevant.
- Change only what the instructions require. Do not change anything outside the specified scope.
- After applying an instruction, delete its `!review` block.

Constraints:
- Do not edit files outside the specified scope.
- If an instruction is unclear or appears to contain a mistake, leave the review block unchanged, do not guess, and explain why.

Success criteria:
- Every `!review` block in scope is applied and removed, or left in place with a stated reason.
- No unrelated code or text is changed.

When finished, provide a short list of:
- Files changed
- Instructions applied
- Review blocks left in place and why
