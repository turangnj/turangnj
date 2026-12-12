# Fuzzy

Fuzzy turns a presentation brief into an editable deck. The user sets the audience, language and slide count, then can reorder, duplicate or revise the resulting slides before exporting a PowerPoint file.

## Implementation

The deck uses a validated, structured representation. The editor and export code can therefore work from the same deck data. Layout choices live in the slide renderer, while generation and PowerPoint export have their own modules.

The project also includes a deterministic demo path. It lets a reviewer evaluate the editor and export workflow without setting up an external model.

**Stack** · Next.js, React, TypeScript, Zod, PptxGenJS

[Source code and setup](https://github.com/turangnj/fuzzy-ai)
