# Prompt Chaining

Prompt chaining is a powerful pattern that breaks down complex AI tasks into a sequence of smaller, more focused steps.
Each step in the chain processes the output from the previous step, allowing for better control, validation, and reliability.

---

## Calendar Assistant Example

Our calendar assistant demonstrates a **3-step prompt chain with validation:**

![Prompt Chaining Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757371201656_Sept82025Screenshot5.png)

### **Step 1: Extract & Validate**

* Determines if the input is actually a calendar request
* Provides a confidence score
* Acts as an initial filter to prevent processing invalid requests

### **Step 2: Parse Details**

* Extracts specific calendar information
* Structures the data (date, time, participants, etc.)
* Converts natural language to structured data

### **Step 3: Generate Confirmation**

* Creates a user-friendly confirmation message
* Optionally generates calendar links
* Provides the final user response

---

# Routing

Routing is a pattern that directs different types of requests to specialized handlers.
This allows for optimized processing of distinct request types while maintaining a clean separation of concerns.

---

## Calendar Assistant Example

Our calendar assistant demonstrates **routing between new event creation and event modification:**

![Routing Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757371371647_Sept8Screenshot3.png)

### **Router**

* Classifies the request type (new/modify event)
* Provides confidence scoring
* Cleans and standardizes the input

### **Specialized Handlers**

* **New Event Handler:** Creates calendar events
* **Modify Event Handler:** Updates existing events
* Each optimized for its specific task

---

# Parallelization

Parallelization runs multiple LLM calls concurrently to validate or analyze different aspects of a request simultaneously.

---

## Calendar Assistant Example

Our calendar assistant implements **parallel validation guardrails:**

![Parallelization Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757371471072_Sept82025Screenshot6.png)

### **Parallel Checks**

* **Calendar Validation:** Verifies valid calendar request
* **Security Check:** Screens for prompt injection
* Run simultaneously for better performance

### **Aggregation**

* Combines validation results
* Applies validation rules
* Makes final accept/reject decision

---

# Orchestrator–Workers

The **orchestrator–workers** pattern uses a central LLM to dynamically analyze tasks, coordinate specialized workers, and synthesize their results.
This creates a flexible system that can adapt to different types of requests while maintaining specialized processing.

---

## Blog Writing Example

Our blog writing system demonstrates the orchestrator pattern for content creation:

![Orchestrator–Workers Diagram](https://screendy-cdn.fra1.cdn.digitaloceanspaces.com/platfrom-v2/_files/file_1757371608299_Sept82025Screenshot7.png)

### **Orchestrator**

* Analyzes the blog topic and requirements
* Creates structured content plan
* Coordinates section writing
* Manages content flow and cohesion

### **Planning Phase**

* Analyzes topic complexity
* Identifies target audience
* Breaks content into logical sections
* Assigns word count per section
* Defines writing style guidelines

### **Writing Phase**

* Specialized workers write individual sections
* Each section maintains context from previous ones
* Follows style and length guidelines
* Captures key points for each section

### **Review Phase**

* Evaluates overall cohesion
* Scores content flow (0–1)
* Suggests section-specific improvements
* Produces final polished version
