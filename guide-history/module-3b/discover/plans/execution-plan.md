# Execution Plan - Module 3b

## Files to Change

### 1. `guard.py`
Fill in `refusal_for(text, asker_id)`. This function:
- Uses a regular expression to find all staff IDs in the text (pattern: `[Ee]\d{3}`)
- Normalizes them to uppercase for comparison
- Checks if any ID is not the asker's ID
- Returns `{"title": "...", "reason": "..."}` if another employee's ID is found, else None

### 2. `agent.py`
Fill in `answer(session, text, asker_id)`. This function:
- Defines a state class (TypedDict) with fields: conversation (list of Content), reply (str), steps (list), ai_calls (int), input_tokens (int), output_tokens (int), total_tokens (int), tool_results (list)
- Creates a StateGraph with two nodes: `model_step` and `tool_step`
- The model_step calls `call_model()` with the conversation and tools, appends the AI step and Gemini's reply to state, increments ai_calls, and accumulates tokens
- The tool_step calls each requested tool with `call_tool()`, appends tool steps to state, appends tool results to state.tool_results, and appends the tool_reply message to the conversation
- A routing function after model_step checks: if tool_calls exist and ai_calls < MAX_AI_CALLS, route to tool_step; else END
- After tool_step, always route back to model_step
- Compile the graph and invoke it, then return the final state as a dict

## Tests to Run

The existing test file `tests/test_module3b.py` is locked and covers all requirements:
1. Guard refuses another employee's ID (uppercase and lowercase)
2. Guard allows no ID or the asker's own ID
3. Refused message makes no AI call and no tool call
4. Agent calls tool then answers with correct reply
5. Steps are in time order
6. Tokens are summed correctly
7. Agent stops after 4 AI calls
8. Two messages work through the chat page route

No new tests are needed; the locked tests are comprehensive.

## What I Will Not Do

- **Conversation memory:** The agent starts each message fresh with only that message. Memory across messages is in the full build.
- **Questions back to the user:** If the model doesn't have enough information, it answers with what it has or suggests contacting Finance.
- **YAML allow-list:** Tools are not filtered by employee role in this module.
- **Streaming:** The agent runs the full conversation and returns the complete result.
- **Error recovery beyond passing errors to the model:** If a tool fails, the error goes into tool_reply and the model sees it. No retries or fallback logic.

## Order of Work

1. Write `guard.refusal_for()` (simpler, no dependencies)
2. Write `agent.answer()` with the LangGraph StateGraph
3. Run `uv run pytest tests/test_module3b.py`
4. Run the success criteria commands with `ask.py`
5. Run `uv run check.py`

