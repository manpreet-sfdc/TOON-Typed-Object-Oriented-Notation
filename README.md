# TOON-Typed-Object-Oriented-Notation

📝 Overview

TOON (Typed Object-Oriented Notation) is an informal but increasingly popular structured data format used in LLM workflows, designed to be:

Human-readable

Easy for LLMs to generate

Less error-prone than JSON

Simple for developers to parse and validate

TOON resembles YAML, but is used as a relaxed, LLM-optimized representation for prompts, agent responses, configuration, and structured outputs.

🚀 Why TOON Exists

Traditional formats like JSON are strict:

Requires quotes

Requires commas

Breaks easily

LLMs frequently produce invalid JSON

YAML is better, but TOON pushes it further:

No strict quoting rules

No commas

Natural indentation

Accepts mixed natural language + structure

Easy for LLMs to output consistently


💡 Key Features of TOON
✔ Human-readable
✔ Indentation-based
✔ Supports lists
✔ Built for LLM prompting
✔ Converts easily to JSON
✔ Accepts comments
✔ Tolerates slight formatting variations


TOON Syntax Example
Basic Object

```
user:
  name: "Alex"
  age: 30
  active: true
```

List Example

```
skills:
  - Python
  - AI
  - Salesforce
```


Nested Structures

```
project:
  name: LLM Research
  contributors:
    - name: Alex
      role: Lead
    - name: Priya
      role: Architect
  status: in-progress
```

Mixed Natural Language + Structure

```
summary: >
  This document describes the project goals and contributors.
metadata:
  version: 1.0
  created: "2024-11-15"

```

TOON is intentionally forgiving — perfect for LLMs.

🔥 Why TOON Works Well With LLMs
1. LLMs rarely output invalid TOON

LLMs struggle with JSON commas and quotes — TOON avoids both.

2. Supports partial completion

LLMs can output incomplete structures without breaking the format.

3. Readable for humans + machines

Ideal for agent systems, chain-of-thought summaries, and config prompts.

4. Easy Parsing

Most languages parse TOON as YAML:

Python → yaml.safe_load()

JavaScript → js-yaml

Go → gopkg.in/yaml.v3


🔄 TOON vs JSON vs YAML

| Feature         | TOON  | JSON | YAML   |
| --------------- | ----- | ---- | ------ |
| Human-friendly  | ⭐⭐⭐⭐⭐ | ⭐⭐   | ⭐⭐⭐⭐   |
| LLM-friendly    | ⭐⭐⭐⭐⭐ | ⭐    | ⭐⭐⭐⭐   |
| Strictness      | Low   | High | Medium |
| Supports agents | ⭐⭐⭐⭐⭐ | ⭐⭐⭐  | ⭐⭐⭐⭐⭐  |


📦 Converting TOON to JSON (Example)

Python

```
import yaml, json

toon = """
user:
  name: Alex
  skills:
    - AI
    - Python
"""

parsed = yaml.safe_load(toon)
print(json.dumps(parsed, indent=2))

```


Output:

```{
  "user": {
    "name": "Alex",
    "skills": ["AI", "Python"]
  }
}

```


🧪 Using TOON in LLM Prompts

Instruction Example

```
You MUST output in TOON format:

summary:
  task: "Analyze the text"
  sentiment: <positive|neutral|negative>
  keywords:
    - ...
    - ...
```


LLM Output Example


```
summary:
  task: "Analyze the text"
  sentiment: positive
  keywords:
    - performance
    - accuracy
```


🧰 Use Cases

LLM agent responses

Prompt templates

Configuration files

Chain-of-thought (hidden or tool-side)

Structured logs for AI pipelines

Data interchange in RAG and MCP systems


📚 Summary

TOON is not an official standard — it’s a practical, LLM-optimized notation that:

Reduces formatting errors

Increases structured output accuracy

Works seamlessly with existing YAML tooling

Is becoming a preferred choice in modern AI agent ecosystems
