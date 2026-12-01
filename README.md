<div align="center">

<img src="assets/banner.svg" alt="GAMEWISE. An autonomous game design research agent that searches the web and writes cited reports." width="100%">

<br>

![Platform](https://img.shields.io/badge/Platform-Google%20Colab-39FF88?style=flat-square&labelColor=1A1036)
![Framework](https://img.shields.io/badge/Framework-LangChain%20Agent-4FE3FF?style=flat-square&labelColor=1A1036)
![Model](https://img.shields.io/badge/Model-gpt--oss--120b%20on%20Groq-FF4FD8?style=flat-square&labelColor=1A1036)
![Search](https://img.shields.io/badge/Search-Tavily%20%2B%20Wikipedia-FFE15A?style=flat-square&labelColor=1A1036)
![Citations](https://img.shields.io/badge/Citations-Checked-39FF88?style=flat-square&labelColor=1A1036)

<a href="https://colab.research.google.com/github/Ahmed-ssam/GAMEWISE/blob/main/GAMEWISE_Autonomous_Game_Design_Research_Agent.ipynb"><img src="assets/btn-colab.svg" alt="Open in Colab" height="56"></a>
<a href="GAMEWISE_Autonomous_Game_Design_Research_Agent.ipynb"><img src="assets/btn-notebook.svg" alt="View notebook" height="56"></a>

</div>

<br>

**GAMEWISE** is an autonomous research agent for video game design. Ask it a question, such as *how do roguelikes keep players coming back?*, and it decides which tools to use, searches the web and Wikipedia, searches again where the evidence is thin, and writes a structured research report. A built-in checker then confirms that every URL in the report was actually returned by a tool during the run.

<div align="center">
<img src="assets/features.svg" alt="Web research, Wikipedia context, autonomous loop, structured report, citation check, safe keys" width="100%">
</div>

## How a research run works

```mermaid
flowchart LR
    Q["Your question"] --> A{"GAMEWISE<br/>reason + act"}
    A -- "search" --> T["Tavily<br/>web search"]
    A -- "background" --> W["Wikipedia"]
    A -- "design focus" --> G["Game research<br/>search"]
    T --> A
    W --> A
    G --> A
    A -- "enough evidence" --> R["Research report"]
    R --> V["Citation check<br/>✓ found · ⚠ not found"]
```

## The agent loop

GAMEWISE follows the **ReAct pattern**: an LLM with tools and a prompt, running in a loop. Each turn it reasons about what is missing, calls a tool, reads the result and decides whether to keep searching or start writing. A recursion limit of 30 keeps the loop from running forever.

<div align="center">
<img src="assets/architecture.svg" alt="ReAct loop diagram with animated tool calls" width="100%">
</div>

| Tool | Source | Used for |
|---|---|---|
| 🌐 **Tavily web search** | Tavily API, 5 results per call | Current, detailed, developer-focused material |
| 📚 **Wikipedia search** | `wikipedia` package, top 3 pages | Background on games, studios and genres |
| 🎮 **Game research search** | Tavily, with a design-focused query prefix | Mechanics, design analysis and developer interviews |

## What the report contains

| Section | Purpose |
|---|---|
| Executive Summary | The answer in a few lines |
| Research Scope | What was and wasn't investigated |
| Key Findings | Claims backed by the sources |
| Game / Mechanics Analysis | How specific systems work and why |
| Comparative Analysis | Side-by-side comparison of games, when relevant |
| Design Insights and Recommendations | Takeaways a designer can use |
| Limitations and Unanswered Questions | Gaps, disagreements between sources, weak evidence |
| References | Exact URLs returned by tools during the run |

The prompt tells the agent never to invent quotes, statistics, titles or URLs, never to claim it has played a game, and to say so when sources disagree.

## Citation check

After each run, `verify_report_citations` pulls every URL out of the report and compares it with the URLs in the tool output. The output looks like this (illustrative numbers):

```
Cited URLs: 9 | Found in tool outputs: 8 | Not found: 1

Verified URL presence:
✓ https://...
URLs not found in tool outputs (review/remove):
⚠ https://...
```

This checks that each source was really retrieved. It doesn't check whether the source is accurate or whether the report quotes it correctly, so read the sources yourself.

## Quick start

You need two free API keys:

| Key | Where to get it |
|---|---|
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) |
| `TAVILY_API_KEY` | [tavily.com](https://tavily.com) |

| Step | What to do |
|---|---|
| 1. Open | Click **Open in Colab** above |
| 2. Add keys | Add both keys to Colab Secrets (the key icon) and turn on notebook access. If you skip this, the notebook asks for them in a hidden prompt |
| 3. Install | Run the install cell |
| 4. Build | Run the model, tools, prompt and agent cells in order |
| 5. Research | Edit `QUESTION` and run the research cell, then the citation check |

> Never paste keys into a code cell or share a notebook that contains them.

## Usage

```python
QUESTION = "Research progression systems in roguelike games. Compare examples and identify design patterns that help players stay engaged."
result, report = run_research(QUESTION)
validation = verify_report_citations(result, report)
```

`run_research` prints a trace of every tool call (the tool and its arguments, not the model's private reasoning), then shows the report as Markdown.

### Questions to try

| Question | Topic |
|---|---|
| How do games teach complex mechanics without overwhelming new players? | Onboarding |
| Compare the progression systems of Hades and Dead Cells. | Progression |
| Research effective level-design techniques for Metroidvania games. | Level design |
| What makes boss fights feel fair but challenging? | Combat design |
| How can educational games reward learning without relying on grind? | Learning design |

## Tech stack

| Layer | Tool |
|---|---|
| Runtime | Google Colab |
| LLM | `openai/gpt-oss-120b` served by [Groq](https://groq.com) (temperature 0.2). Change `MODEL_NAME` to any Groq model that supports tool calling |
| Agent | `langchain.agents.create_agent` |
| Web search | [`langchain-tavily`](https://pypi.org/project/langchain-tavily/) `TavilySearch` |
| Background | [`wikipedia`](https://pypi.org/project/wikipedia/) |
| Validation | A regex URL extractor that compares the report against tool messages |

## Limitations

- The model can still hallucinate. The citation check only confirms that a URL was retrieved.
- Search results can be biased, out of date, promotional or incomplete.
- Wikipedia is used for background, not for detailed design claims.
- The game research search is a reworded Tavily query, not a separate search engine.
- API quotas and rate limits depend on your Groq and Tavily accounts.

### Ideas for next steps

1. Score each source's quality.
2. Make the agent look for counterexamples.
3. Return findings and sources in a structured output schema.
4. Add game-specific sources such as developer blogs or GDC talks.
5. Wrap the notebook in a small Gradio UI.

## Project structure

```
.
├── GAMEWISE_Autonomous_Game_Design_Research_Agent.ipynb   # the notebook
├── README.md
└── assets/                                                # animated SVGs for this README
    ├── banner.svg
    ├── features.svg
    ├── architecture.svg
    ├── btn-colab.svg
    └── btn-notebook.svg
```

## Credits

Built by **Ahmed Elmasry** ([@Ahmed-ssam](https://github.com/Ahmed-ssam)) as an autonomous research agent workshop project, using LangChain, Groq, Tavily and Wikipedia.
