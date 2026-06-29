# QikOffice LLM Meeting Scheduler

An optimization pipeline built to transform unstructured, natural language inputs into rigid, schema-validated JSON data structures utilizing the native Google GenAI client architecture.

## Technical Capabilities
* **Schema Enforcement:** Employs Pydantic models to guarantee structural data types and prevent output parsing failures.
* **Instruction Segmentation:** Utilizes Gemini's generate_content to interact with the LLM through the API form the Python terminal.
* **Production Validation:** Eliminates non-deterministic formatting drift, ensuring consistency across data runs.

## Stack
* Python 3.10+
* Pydantic
* Google GenAI SDK (`gemini-2.5-flash`)

