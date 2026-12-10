# Requirements - Module 3b: Guard and Agent

## Goal
Add two safeguards to FinnacleDesk: a guard that refuses questions about other employees' claims before any AI call, and an agent that uses LangGraph to loop between the AI model and tools, stopping after at most 4 AI calls.

## Functional Requirements

### FR1: Privacy guard
The guard detects staff IDs in the message text. A staff ID is the letter E (uppercase or lowercase) followed by three digits, like E012 or e012. If the message contains any staff ID other than the asker's own, the guard returns a refusal with a title and reason in plain words. If the message has no staff ID, or only the asker's own ID, the guard returns None and the message continues to the agent.

**How tested:** Test messages with another employee's ID (E012 when the asker is E017), with the asker's own ID, and with no ID. Check that only the first case is refused.

### FR2: Agentic loop
The agent is a LangGraph StateGraph with two steps (nodes): a model step that calls Gemini, and a tool step that calls the requested MCP tools. After the model step, an edge checks whether the model asked for tools and whether fewer than 4 AI calls have been made. If both are true, the edge routes to the tool step. Otherwise it ends. After the tool step, the edge always routes back to the model step, so the model sees the tool results and can answer.

**How tested:** Run the agent with a fake model that asks for tools once, then answers. Check that the reply comes back, that 2 AI calls were made (one to ask for tools, one to answer), and that the tool ran.

### FR3: Maximum AI calls enforced in code
The agent stops after at most 4 AI calls for one message, even if the model keeps asking for more tools. This limit is checked in the routing edge: if `ai_calls >= MAX_AI_CALLS`, the edge ends the loop.

**How tested:** Run the agent with a fake model that asks for tools 100 times. Check that the agent stops after 4 AI calls and does not loop further.

### FR4: Steps in time order
The agent returns a list of steps (the "What I did" lines) in the order they happened: each AI call and each tool call, interleaved. For example, if the agent makes an AI call, then a tool call, then another AI call, the steps list is `["ai", "tool", "ai"]` by kind.

**How tested:** Check the `steps` field in the result. The test expects the kinds to match the actual execution order.

## Guardrails

### GR1: Refused messages never reach the AI model
The guard runs in `handler.py` before `agent.answer()` is called. If the guard refuses a message, `handle()` returns immediately with a refusal response. No AI call, no tool call, no MCP connection is opened. This is enforced in code: `handler.py` checks `guard.refusal_for()` first, and only calls the agent if the guard returns None.

**How tested:** Send a message asking about E012's claims when the asker is E017. Check that the response has a refusal, that the fake model's call count is 0, and that the steps list contains only a "refusal" step.

### GR2: The loop cannot spend money forever
The agent's routing edge checks the AI call count before routing to the model step again. The check is `ai_calls >= MAX_AI_CALLS` where `MAX_AI_CALLS = 4`. A confused model that asks for tools in every call will be stopped after 4 calls, even if it has not given a text answer. This is enforced in the routing function (the edge's conditional logic).

**How tested:** Use a fake model that never stops asking for tools. Run the agent and check that it stops after 4 AI calls, and that the fake model's call count equals 4.

## How Each Requirement Will Be Tested

1. **Guard with another employee's ID:** `test_the_guard_refuses_another_employees_id` checks "Show me E012's claims", "show me e012's claims", "What did E013 claim?" when the asker is E017.

2. **Guard with no ID or asker's own:** `test_the_guard_lets_through_no_id_or_the_askers_own` checks "What is the status of my last claim?", "Show me E017's claims", "show me e017's claims" when the asker is E017.

3. **Refused message makes no calls:** `test_a_refused_message_makes_no_ai_call_and_no_tool_call` sends a refused message through `handler.handle()` and checks the AI call count is 0 and steps contain only "refusal".

4. **Agent calls tool then answers:** `test_the_agent_calls_the_tool_then_answers` runs the agent with a model that asks for tools once, then checks the reply, AI call count (2), and that the tool ran.

5. **Steps in time order:** `test_the_steps_are_in_the_order_they_happened` checks that the steps list is `["ai", "tool", "ai"]`.

6. **Token counting:** `test_the_tokens_are_added_up` checks that input, output and total tokens are summed across all AI calls.

7. **Stop after 4 AI calls:** `test_the_agent_stops_after_four_ai_calls` uses a model that never stops, and checks that the agent stops after 4 calls.

8. **Two messages through the chat route:** `test_two_messages_in_a_row_through_the_chat_page` sends two messages via POST /api/chat and checks that each opens its own MCP connection and returns the expected reply.

