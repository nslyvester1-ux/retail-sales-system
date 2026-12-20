# Retail Sales and Profitability System

An interactive MBA sales dashboard for the 2020–2023 retail dataset.

[Open the hosted dashboard](https://nslyvester1-ux.github.io/retail-sales-system/)

## Excel and PDF assistant

The GitHub Pages site includes the charts, filters and one Data Assistant. Select **Ask your data**. The assistant automatically connects to WrenAI, RAGFlow and DeepSeek through the temporary secure laptop connection, including on mobile devices. It uses the dashboard's Excel analysis when the full service is offline.

The full assistant uses WrenAI to calculate figures from the workbook, RAGFlow to retrieve and cite the sales report, and DeepSeek to explain the results in plain language. Its source is in `local-ai.zip`. GitHub Pages serves the public dashboard interface. The Python service and RAGFlow containers run on the user's laptop. The account-free mobile connection is temporary and requires the laptop to remain running. The public assistant has usage limits, and its API credential remains on the laptop.

## Run the full assistant on Windows

The original laptop installation can be opened with its existing `Open-Retail-Dashboard.cmd` launcher. On a fresh Windows computer, install Python 3.12, Git, and Docker Desktop with WSL 2. Download this repository and extract local-ai.zip alongside index.html and the workbook. Put the original private PDF `1 Sales Report 2020-2023.pdf` in Downloads, and launch `local-ai/Setup-Local-AI.cmd`. The setup downloads RAGFlow v1.1.0, creates a local WrenAI database, and indexes the PDF. It can take considerable time on a laptop CPU. For later sessions, start Docker Desktop and open `local-ai/Open-Local-AI.cmd`.

Connect DeepSeek using the chatbot's private connection form. The PDF, generated database, local credentials, API keys, and report index are private local files and are excluded from this repository.

## Verified with the original data

| Question | Answer | Report page |
| --- | --- | --- |
| Highest profit division in 2023 | Kapit, 86,463.54 | 24 |
| Q4 2022 order count | 332 distinct orders | 234 |
| Tables shipping-cost comparison | 5.28 times other products, 89.5% of lines sent by Delivery Truck | 104–105 |

Amounts use the unspecified currency in the source workbook. The published website is intended for educational analysis.
