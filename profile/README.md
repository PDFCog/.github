<div align="center">

<img src="https://pdfcog.com/logo-512.png" width="96" alt="PDFCog logo">

# PDFCog

**The PDF API for developers and AI agents.**
55 PDF operations, and invoices read into JSON with a totals check.

[![Website](https://img.shields.io/badge/pdfcog.com-black?logo=googlechrome&logoColor=white)](https://pdfcog.com)
[![Docs](https://img.shields.io/badge/docs-pdfcog.com%2Fdocs-blue)](https://pdfcog.com/docs/)
[![PyPI](https://img.shields.io/pypi/v/pdfcog?label=pypi)](https://pypi.org/project/pdfcog/)
[![npm](https://img.shields.io/npm/v/n8n-nodes-pdfcog?label=n8n%20node)](https://www.npmjs.com/package/n8n-nodes-pdfcog)
[![YouTube](https://img.shields.io/badge/YouTube-%40pdfcog-red?logo=youtube)](https://www.youtube.com/@pdfcog)

</div>

---

### Try it without a key

```bash
curl https://pdfcog.com/api/v1/read -F file=@document.pdf
```

### Open source

| Repo | What it is |
|---|---|
| [**invoice-kit**](https://github.com/PDFCog/invoice-kit) | TypeScript library for e-invoices: write, read and check Factur-X, ZUGFeRD and XRechnung. `npm install @pdfcog/invoice-kit` |
| [**agent-toolkit**](https://github.com/PDFCog/agent-toolkit) | Everything an AI agent needs to use PDFCog: MCP configuration, skills, the Python client and CLI, LangChain and LlamaIndex tools, tool definitions and recipes. |
| [**invoice-benchmark**](https://github.com/PDFCog/invoice-benchmark) | How we test the invoice reader: generators, a scorer, 286 published invoices by link, and every miss. |

### Use PDFCog from

| | |
|---|---|
| **Claude, Cursor, VS Code** | MCP server at `https://api.pdfcog.com/mcp` ([guide](https://pdfcog.com/docs/mcp/)) |
| **Python, LangChain, LlamaIndex** | `pip install pdfcog` ([guide](https://pdfcog.com/docs/python/)) |
| **A terminal** | `pdfcog` command, in the same package ([guide](https://pdfcog.com/docs/cli/)) |
| **Agent skills** | `npx skills add pdfcog/agent-toolkit` |
| **n8n** | `n8n-nodes-pdfcog` community node |
| **Any language** | REST API ([reference](https://pdfcog.com/api-reference/)) |

<div align="center">

[Invoice parser](https://pdfcog.com/invoice-parser-api/) · [Benchmark](https://pdfcog.com/benchmark/) · [Free PDF reader](https://pdfcog.com/read/) · [contact@pdfcog.com](mailto:contact@pdfcog.com)

</div>
