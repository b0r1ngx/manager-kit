# 🎁 Manager Kit

A ready-made set of skills for managers, analysts, designers, and product managers — for working with documents, spreadsheets, and images.

---

## 📦 Kit Structure

```
manager-kit/
├── README.md                 # Documentation
├── LICENSE                   # MIT License
├── requirements.txt          # Python dependencies
├── setup.py                  # Environment check script
└── .roo/skills/              # Skills for RooCode
    ├── doc-reader/           # Reading .doc, .docx, .csv
    │   └── SKILL.md
    ├── spreadsheet-reader/   # Analyzing .xls, .xlsx, .csv
    │   └── SKILL.md
    ├── image-analyzer/       # OCR and image analysis
    │   └── SKILL.md
    ├── doc-image-extractor/  # Extracting + analyzing images from documents
    │   └── SKILL.md
    └── manager-workflow/     # Orchestration of all skills for complex tasks
        └── SKILL.md
```

---

## 🚀 Quick Start

### 1. Installation
1. Code -> Download ZIP
1. Unpack the downloaded archive
1. Open VSCode
1. Install the [RooCode](https://marketplace.visualstudio.com/items?itemName=RooCodeInc.roo-code) extension
1. Open the unpacked folder (VSCode -> File -> Open Folder -> select the folder)
1. Place the folders/files you need to work with for the task you want to assign to the AI (LLM). Move these folders/files into the unpacked folder

### 2. First prompt for the initial interaction with the Kit
`Read AGENTS.md and do everything needed so the user can work with and use skills going forward.`

### 3. Use in chat (RooCode or another plugin/proxy to the LLM executor)
Make natural requests:
```
• "Read quarterly_report.docx and highlight the key points"
• "What insights can be found in sales_data.xlsx?"
• "Extract and describe images from presentation.pptx"
• "Analyze this spec document with tables and mockups"
```

---

## 🔧 Skill Capabilities

| Skill | Formats | What it does | For whom |
|-------|---------|--------------|----------|
| **doc-reader** | .doc, .docx, .csv | Text extraction, structure, metadata | All managers |
| **spreadsheet-reader** | .xls, .xlsx, .csv | Data analysis, statistics, insights | Analysts, sales |
| **image-analyzer** | .png, .jpg, .webp | OCR, visual description, mockup analysis | Designers, PM |
| **doc-image-extractor** | .docx, .xlsx, .pptx | Extracting images from documents + their analysis | Anyone working with reports |
| **manager-workflow** | All above | Skill coordination, report synthesis | For cross-cutting tasks |

---

## 🔐 Security and Privacy

> ⚠️ Important when working with confidential data:

- Do not upload internal documents to public AI APIs without approval
- Mask personal data (names, emails, IDs) before sending
- Skills run locally when possible; cloud OCR requires explicit consent
- Delete temporary files after analysis if they are no longer needed

---

## 🛠 Customization

### Add your own skill
1. Create a folder: `.roo/skills/your-skill/`
2. Add `SKILL.md` with frontmatter:
```yaml
---
name: your-skill
description: Clear description of when to use this skill
---
```
3. Write AI instructions in markdown

### Adapt for your company
Edit any `SKILL.md` to:
- Add corporate terminology
- Customize the output format to match your templates
- Include compliance requirements or brand guidelines

---

## 📋 Skill Format (Agent Skills)

Skills follow the [Awesome Skills](https://awesome-skills.com/) specification and are compatible with:
- **RooCode**: auto-loaded from `.roo/skills/` in the project or `~/.roo/skills/` globally [[32]]
- **GitHub Copilot**: via workspace custom instructions [[38]]
- **Claude Code**: structure `~/.config/claude-code/skills/` [[1]]

Each `SKILL.md` contains:
```yaml
---
name: skill-name          # Must match the folder name
description: When to use this skill
---
# AI instructions in markdown
# - When to activate
# - Step-by-step actions
# - Output format
# - Error handling
```

---

## 🔄 Updating Skills

Skills are loaded "on demand" (progressive disclosure) [[32]]:
1. Roo reads only the frontmatter (`name`, `description`) for matching
2. When a request matches — the full `SKILL.md` is loaded
3. Additional files (scripts, templates) are loaded via references in the instructions

This allows having many skills without overloading the base prompt.

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not loading | Verify that `name` in SKILL.md exactly matches the folder name |
| File not found | Use absolute paths or make sure the file is in the workspace |
| Low OCR accuracy | Try higher quality images or specify the language |
| Timeout on large files | Process in parts: "extract section X" |
| CSV encoding errors | The skill tries utf-8 → latin-1 → cp1252; if that doesn't help — convert the file beforehand |

---

> 💡 **Tip**: Start with `manager-workflow` for complex requests — it will automatically distribute tasks among specialized skills.
