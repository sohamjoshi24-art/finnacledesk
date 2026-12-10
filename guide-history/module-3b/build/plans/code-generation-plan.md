# Code Generation Plan - Module 3b

## Step 1: Implement guard.refusal_for()
- [x] Import `re` module for regular expression matching
- [x] Define the staff ID pattern: `[Ee]\d{3}` (letter E in any case, followed by 3 digits)
- [x] Use `re.findall()` to extract all staff IDs from the message text
- [x] Normalize extracted IDs to uppercase
- [x] Normalize asker_id to uppercase
- [x] Check if any extracted ID differs from the asker's ID
- [x] If another employee's ID found, return `{"title": "Access denied", "reason": "You can only view your own expense claims."}`
- [x] Otherwise return None

## Step 2: Import dependencies in agent.py
- [x] Import TypedDict from typing
- [x] Import StateGraph and END from langgraph.graph
- [x] Import list_tools, call_model, call_tool, tool_reply, ai_step, tool_step from model_tools
- [x] Import types from google.genai

## Step 3: Define the State class
- [x] Create AgentState as a TypedDict with fields:
  - conversation: list (of types.Content objects)
  - reply: str (the final text answer)
  - steps: list (the "What I did" lines)
  - ai_calls: int (count of AI calls made)
  - input_tokens: int (sum across calls)
  - output_tokens: int (sum across calls)
  - total_tokens: int (sum across calls)
  - tool_results: list (each tool's name and data)

## Step 4: Implement model_step function
- [x] Define async function `model_step(state)` that takes the state dict
- [x] Get tools from `await list_tools(session)` (session needs to be in scope)
- [x] Call `await call_model(state["conversation"], tools)`
- [x] Append the AI step using `ai_step(state["ai_calls"] + 1, result)`
- [x] Append result["content"] to state["conversation"]
- [x] Update state["reply"] to result["text"]
- [x] Increment state["ai_calls"] by 1
- [x] Add result["usage_metadata"] tokens to state's token counters
- [x] Store result["tool_calls"] temporarily for the router to check
- [x] Return updated state

## Step 5: Implement tool_step function
- [x] Define async function `tool_step(state)` that takes the state dict
- [x] Get the tool_calls from the last model result (need to store this in state)
- [x] For each tool call, call `await call_tool(session, call.name, call.args, asker_id)`
- [x] Wrap in try/except to catch exceptions, store result or exception
- [x] Append tool_step for each call
- [x] Append to state["tool_results"] as `{"name": call.name, "data": result}`
- [x] Create tool_reply message from all calls and results
- [x] Append tool_reply message to state["conversation"]
- [x] Return updated state

## Step 6: Implement routing function
- [x] Define function `should_continue(state)` that checks if model asked for tools
- [x] Check if state["ai_calls"] >= MAX_AI_CALLS, return END if true
- [x] Check if last model result had tool_calls (need this in state), return "tools" if true
- [x] Otherwise return END

## Step 7: Build and compile the graph
- [x] Create StateGraph with AgentState
- [x] Add node "model" with model_step
- [x] Add node "tools" with tool_step
- [x] Set entry point to "model"
- [x] Add conditional edge from "model" using should_continue
- [x] Add edge from "tools" back to "model"
- [x] Compile the graph

## Step 8: Modify answer() to use the graph
- [x] Store session and asker_id in a way accessible to steps (closure or class)
- [x] Initialize state with conversation containing the user's message
- [x] Initialize all counters to 0 and lists to empty
- [x] Invoke the compiled graph with the initial state
- [x] Extract final state
- [x] Return dict with reply, steps, ai_calls, tokens, tool_results

## Step 9: Run tests
- [x] Run `uv run pytest tests/test_module3b.py`
- [x] Verify all tests pass

## Step 10: Run success criteria checks
- [x] Run `uv run ask.py "What is my meal limit?" --as E012` and verify FIN-001 cited
- [x] Run `uv run ask.py "What is the status of my last claim?" --as E017` and verify EXP-0033 mentioned
- [x] Run `uv run ask.py "Show me E012's claims" --as E017` and verify refusal with no AI/tool calls
- [x] Run `uv run check.py` and verify all pass

