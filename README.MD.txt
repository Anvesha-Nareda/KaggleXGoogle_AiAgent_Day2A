🤖 Kaggle × Google | 5-Day AI Agents Intensive — DAY 2a: Agent Tools

🧠 Assignment 2a: Exploring Agent Tools

This notebook is part of the Kaggle × Google “5 Days of AI Agents” workshop (Day 2a). It focuses on understanding how AI agents use tools to perform tasks efficiently. All work here is recreated for educational and practice purposes.

📌 Objectives

- Learn how AI agents can use custom tools.
- Explore step-by-step agent workflows.
- Understand how built-in code execution ensures accurate calculations.
- Implement error handling and strict instruction adherence in agents.


🛠 Steps and Explanations

1. Setup and Authentication
- Configured the Gemini API key to access Google AI models securely.
- Ensured all API calls are authenticated before running the agent workflows.

2. Importing ADK Components
- Imported necessary agent, runner, session, and tool components from ADK.
- These components allow us to create, run, and manage agents efficiently.

3. Defining Helper Functions
- Added functions to process agent responses.
- Ensures Python code or tool outputs are cleanly displayed and readable.

4. Configuring Retry Options
- Set up automatic retries for API requests in case of temporary failures.
- Handles errors like rate limits or server issues gracefully.

5. Building Custom Tools
- Created fee lookup tool to return payment method fees.
- Created currency exchange tool to provide rates for INR, JPY, USD, and EUR.
- Tools normalize input, handle errors, and provide clear outputs.

6. Creating a Basic Currency Agent
- Combined custom tools into an agent to:
  - Calculate fees
  - Convert currencies
  - Show step-by-step results
- Agent ensures no guessing—uses only tool-provided data.

7. Using Built-in Code Executor
- Introduced a calculation agent that performs Python calculations automatically.
- Ensures all math operations are accurate and reproducible.
- Parent agent reads results and presents a clear, structured output.

8. Enhanced Agent Workflow
- Combined fee tool, exchange rate tool, and calculation agent into an enhanced currency agent.
- Agent performs multi-step operations:
  - Fee lookup
  - Exchange rate lookup
  - Final conversion using code execution
- Outputs final converted amount, fee details, and step-by-step explanation.


📚 Key Learnings

- How AI agents can integrate multiple tools for complex workflows.
- How built-in code execution ensures reliable, error-free calculations.
- Importance of step-by-step processing and error handling in agent tasks.
- Understanding structured instruction following for AI agents.


🔧 Tools and Concepts Explored

- Custom tools (fee lookup, currency exchange)  
- Multi-step agent workflows  
- Built-in code executor for Python calculations  
- Error handling, retry options, and strict instructions in agents  


