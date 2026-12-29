<div align="center">

<img src="https://pdfcog.com/logo-512.png" width="96" alt="PDFCog logo">

# PDFCog

**The PDF API for developers and AI agents.**

55 PDF operations behind one API. Invoices come back as JSON with a totals check to the cent.

[![Website](https://img.shields.io/badge/pdfcog.com-black?logo=googlechrome&logoColor=white)](https://pdfcog.com)
[![Docs](https://img.shields.io/badge/docs-pdfcog.com%2Fdocs-blue)](https://pdfcog.com/docs/)
[![npm](https://img.shields.io/npm/v/pdfx.js?label=pdfx.js&color=cb3837&logo=npm)](https://www.npmjs.com/package/pdfx.js)
[![npm](https://img.shields.io/npm/v/%40pdfcog%2Finvoice-kit?label=%40pdfcog%2Finvoice-kit&color=cb3837&logo=npm)](https://www.npmjs.com/package/@pdfcog/invoice-kit)
[![npm](https://img.shields.io/npm/v/upload-guard?label=upload-guard&color=cb3837&logo=npm)](https://www.npmjs.com/package/upload-guard)
[![PyPI](https://img.shields.io/pypi/v/pdfcog?label=pdfcog&logo=pypi&logoColor=white)](https://pypi.org/project/pdfcog/)
[![n8n node](https://img.shields.io/npm/v/n8n-nodes-pdfcog?label=n8n%20node)](https://www.npmjs.com/package/n8n-nodes-pdfcog)
[![YouTube](https://img.shields.io/badge/YouTube-%40pdfcog-red?logo=youtube)](https://www.youtube.com/@pdfcog)

[Get a free key](https://pdfcog.com/signup/) · [Docs](https://pdfcog.com/docs/) · [API reference](https://pdfcog.com/api-reference/) · [Playground](https://pdfcog.com/playground/)

</div>

---

## Try it in ten seconds

No key and no account. Read the text of any PDF:

```bash
curl https://pdfcog.com/api/v1/read -F file=@document.pdf
```

## Open source

| Project | What it is | Start here |
|---|---|---|
| [**pdfx.js**](https://www.npmjs.com/package/pdfx.js) | A PDF engine in Rust and WebAssembly: renders pages to PNG, and extracts tables, reading order and `Label: value` fields. 5.3× faster text and 1.5× faster rendering than pdf.js on its own 1,135 test files, 98.9% pixel match, 0 dependencies, 2.2 MB installed. | `npm install pdfx.js` |
| [**invoice-kit**](https://github.com/PDFCog/invoice-kit) | E-invoices for TypeScript. Write, read and check Factur-X, ZUGFeRD and XRechnung, offline, with two small dependencies. Tested against Mustang, KoSIT and veraPDF. | `npm install @pdfcog/invoice-kit` |
| [**agent-toolkit**](https://github.com/PDFCog/agent-toolkit) | Everything an AI agent needs to work with PDFs: MCP configuration, agent skills, the Python client and CLI, LangChain and LlamaIndex tools, and JSON tool definitions. | `pip install pdfcog` |
| [**upload-guard**](https://github.com/PDFCog/upload-guard) | Checks an uploaded Excel, Word, PowerPoint, PDF or CSV file before your parser opens it: zip bombs, macros, scripts and dangerous formulas. Rust core in one small WebAssembly file, no dependencies. | `npm install upload-guard` |
| [**invoice-benchmark**](https://github.com/PDFCog/invoice-benchmark) | An open test for invoice readers: generators, a scorer and 286 published invoices by link. Our own results are in it, with every miss. | `python3 generate.py` |

## Read and draw a PDF, locally

```js
import { extract, render } from "pdfx.js";

const doc = await extract("invoice.pdf");
doc.pages[0].tables[0].rows;   // [["Description", "Qty", "Unit price", "Amount"], ["Brand workshop (full day)", "2", "1.250,00", "2.500,00"], ...]
doc.pages[0].fields;           // [{ key: "Invoice No", value: "NL-2026-0412", ... }, ...]

const [page1] = await render("invoice.pdf", { pages: [1], scale: 2 });   // PNG bytes, no canvas needed
```

Everything runs in your own process. `npx pdfx.js mcp` gives agents the same tools.

## An invoice in, JSON out

```python
from pdfcog import PDFCog

invoice = PDFCog().run(          # reads PDFCOG_API_KEY; a free key takes a minute
    "parse-document",
    url="https://pdfcog.com/samples/invoices/eu-invoice.pdf",
    templateId="invoice",
)

invoice["fields"]["total"]      # {"amount": 9353.4, "currency": "EUR"}
invoice["items"][0]             # {"description": "Brand workshop (full day)", "quantity": 2, "unitPrice": 1250, "amount": 2500}
invoice["checks"]["passed"]     # True: the line items, subtotal, tax and total add up to the cent
```

The reader works by rules, not a language model, so the same file always gives the same answer.

## An e-invoice from a plain object

```ts
import { check, writeCii } from "@pdfcog/invoice-kit";

const issues = check(invoice);                      // every broken EN 16931 rule, by its official id
const xml = writeCii(invoice, "xrechnung");         // or "factur-x-en16931", "zugferd-en16931"
```

## A safety check for uploads

```js
import { checkFile } from "upload-guard";

const { safe, issues } = await checkFile("uploads/report.xlsx");
// safe: false
// issues: [{ code: "macro", severity: "block", message: "Contains macros", part: "xl/vbaProject.bin" }]
```

It runs in your own process, so the file is sent nowhere.

## Use PDFCog from

| Where | How |
|---|---|
| **Claude, Cursor, VS Code** | MCP server at `https://api.pdfcog.com/mcp` ([guide](https://pdfcog.com/docs/mcp/)) |
| **Any agent with skills** | `npx skills add pdfcog/agent-toolkit` |
| **Python, LangChain, LlamaIndex** | `pip install pdfcog` ([guide](https://pdfcog.com/docs/python/)) |
| **A terminal** | The `pdfcog` command, in the same package ([guide](https://pdfcog.com/docs/cli/)) |
| **Node, browsers, Workers** | `npm install pdfx.js` to render and read PDFs locally ([npm](https://www.npmjs.com/package/pdfx.js)) |
| **TypeScript** | `npm install @pdfcog/invoice-kit` for e-invoices ([repo](https://github.com/PDFCog/invoice-kit)) |
| **Node, Bun, browsers, Workers** | `npm install upload-guard` to check uploads before parsing ([repo](https://github.com/PDFCog/upload-guard)) |
| **n8n** | The [`n8n-nodes-pdfcog`](https://www.npmjs.com/package/n8n-nodes-pdfcog) community node |
| **Any language** | REST API ([reference](https://pdfcog.com/api-reference/)) |

<div align="center">

[Invoice parser](https://pdfcog.com/invoice-parser-api/) · [Benchmark](https://pdfcog.com/benchmark/) · [Free PDF reader](https://pdfcog.com/read/) · [Pricing](https://pdfcog.com/pricing/) · [contact@pdfcog.com](mailto:contact@pdfcog.com)

</div>
