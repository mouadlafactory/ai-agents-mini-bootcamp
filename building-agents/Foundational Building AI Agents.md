# Building Effective AI Agents

Most successful AI applications I've seen are built with custom building blocks, not frameworks. This is because most effective “AI agents” aren't actually that agentic at all — they're mostly deterministic software with strategic LLM calls placed exactly where they add value.

The problem is that most frameworks push the “give an LLM some tools and let it figure everything out” approach. But in reality, you don't want your LLM making every decision. You want it handling the one thing it's good at — reasoning with context — while your code handles everything else.

**The solution is simpler than most frameworks make it seem.**
Here's the approach that actually works:

* Break down what you're actually building into fundamental components
* Solve each problem with proper software engineering best practices
* **ONLY INCLUDE AN LLM STEP** when it's impossible to solve with deterministic code

Making an LLM API call is the most expensive and most dangerous operation in modern software development. While incredibly powerful, you want to avoid it at all costs and only use it when absolutely necessary.

This is especially true for background automation systems. There's a huge difference between building personal assistants (like ChatGPT, Cursor) where users are in the loop, versus building fully automated systems that process information or handle workflows without human intervention. Most of you aren't building the next ChatGPT — you're building background automations to make your work or company more efficient.

**But when you do make that LLM call, it's all about context engineering.**
To get a good answer back, you need the right context at the right time sent to the right model. You need to pre-process all available information, prompts, and user input so the LLM can easily and reliably solve the problem. This is the most fundamental skill in working with LLMs.

AI agents are simply workflows — directed acyclic graphs (DAGs) if you're being precise, or just graphs if you include loops. Most steps in these workflows should be regular code — not LLM calls.

---

## The 7 Building Blocks

Given all of this, you only need these seven core building blocks to solve almost any business problem. Take your big problem, break it down into smaller problems, then solve each one using these building blocks chained together — that’s how you build effective AI agents.

---

### 1. Intelligence

**The only truly “AI” component**

This is where the magic happens — and it’s surprisingly simple. You send text to an LLM, it thinks about it, and sends text back. That’s it.
**Without this, you just have regular software.**
The tricky part isn't the LLM call itself — it's everything else you need to build around it.

![Intelligence Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369210860_Sept8Screenshot.png)

```python
"""
Intelligence: The "brain" that processes information and makes decisions using LLMs.
This component handles context understanding, instruction following, and response generation.
"""
from openai import OpenAI

def basic_intelligence(prompt: str) -> str:
    client = OpenAI()
    response = client.responses.create(model="gpt-4o", input=prompt)
    return response.output_text

if __name__ == "__main__":
    result = basic_intelligence(prompt="What is artificial intelligence?")
    print("Basic Intelligence Output:")
    print(result)
```

---

### 2. Memory

**Context persistence across interactions**

LLMs don't remember anything from previous messages. **Without memory, each interaction starts from scratch** because LLMs are stateless. So you need to manually pass in the conversation history each time.

![Memory Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369304258_Sept8Screenshot1.png)

```python
"""
Memory: Stores and retrieves relevant information across interactions.
This component maintains conversation history and context to enable coherent multi-turn interactions.
"""
from openai import OpenAI

client = OpenAI()

def ask_joke_without_memory():
    response = client.responses.create(
        model="gpt-4o-mini",
        input=[{"role": "user", "content": "Tell me a joke about programming"}],
    )
    return response.output_text
```

*(continues with follow-up and memory examples…)*

---

### 3. Tools

**External system integration capabilities**

Most of the time, you need your LLM to actually do stuff, not just chat.
**Pure text generation is limited** — you want to call APIs, update databases, or read files.

![Tools Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369439806_Sept82025Screenshot1.png)

```python
"""
Tools: Enables agents to execute specific actions in external systems.
"""
import json, requests
from openai import OpenAI

def get_weather(latitude, longitude):
    response = requests.get(
        f"https://api.open-meteo.com/v1/forecast?latitude={latitude}&longitude={longitude}&current=temperature_2m"
    )
    return response.json()["current"]["temperature_2m"]
```

---

### 4. Validation

**Quality assurance and structured data enforcement**

LLMs are probabilistic — they may produce inconsistent outputs.
You validate the JSON output against a predefined schema.

![Validation Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369525647_Sept8Screenshot2.png)

```python
"""
Validation: Ensures LLM outputs match predefined data schemas.
"""
from openai import OpenAI
from pydantic import BaseModel

class TaskResult(BaseModel):
    task: str
    completed: bool
    priority: int
```

---

### 5. Control

**Deterministic decision-making and process flow**

Use `if/else` logic to direct flow based on conditions.
This is **normal business logic** you’d write in any application.

![Control Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369599971_Sept82025Screenshot2.png)

```python
"""
Control: Provides deterministic decision-making and process flow control.
"""
from openai import OpenAI
from pydantic import BaseModel
from typing import Literal

class IntentClassification(BaseModel):
    intent: Literal["question", "request", "complaint"]
    confidence: float
    reasoning: str
```

---

### 6. Recovery

**Graceful failure management**

**Things will go wrong** — APIs fail, LLMs hallucinate, or rate limits hit.
Use try/catch blocks and fallback responses.

![Recovery Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369709081_Sept82025Screenshot3.png)

```python
"""
Recovery: Manages failures and exceptions gracefully in agent workflows.
"""
from typing import Optional
from openai import OpenAI
from pydantic import BaseModel

class UserInfo(BaseModel):
    name: str
    email: str
    age: Optional[int] = None
```

---

### 7. Feedback

**Human oversight and approval workflows**

Some decisions are too critical for full automation.
Add **human-in-the-loop** steps for approval before execution.

![Feedback Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757369783175_Sept82025Screenshot4.png)

```python
"""
Feedback: Provides strategic points where human judgement is required.
"""
from openai import OpenAI

def get_human_approval(content: str) -> bool:
    print(f"Generated content:\n{content}\n")
    response = input("Approve this? (y/n): ")
    return response.lower().startswith("y")
```