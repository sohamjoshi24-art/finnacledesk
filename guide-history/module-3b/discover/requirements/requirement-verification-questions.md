# Requirements Verification Questions - Module 3b

## Question 1: Staff ID detection pattern
When detecting another employee's staff ID in the message, which pattern should the guard match?

**A.** Only exact uppercase format like `E012` (Recommended)  
**B.** Uppercase or lowercase like `E012` or `e012`  
**C.** With or without the E prefix: `E012` or just `012`  
**D.** Other (please describe)

**Why B is recommended:** The task says "for example E012 or e012" and the test file explicitly checks both cases. People naturally type in lowercase.

[Answer]: D - Match the letter E (uppercase or lowercase), followed by exactly 3 or 4 digits, as a whole word.

---

## Question 2: What counts as "naming another employee's ID"?
If the message contains multiple staff IDs, what should happen?

**A.** Refuse if any ID other than the asker's appears, even if the asker's ID also appears (Recommended)  
**B.** Refuse only if all IDs are other people's (allow if the asker's ID is also mentioned)  
**C.** Check only the first ID mentioned  
**D.** Other (please describe)

**Why A is recommended:** The guardrail is "refuse a question about another employee's claims." If someone asks "Compare my claims E017 with E012's", they're still asking about E012.

[Answer]: A

---

## Question 3: LangGraph state structure
What fields should the agent's state track?

**A.** Only conversation (list of Content) and reply (string) (Recommended)  
**B.** Conversation, reply, steps, tokens, tool_results, ai_calls  
**C.** Add a "should_continue" flag to control the edge  
**D.** Other (please describe)

**Why B is recommended:** The return value needs steps, tokens, tool_results and ai_calls. The state should track everything that gets built up across the loop, so each step can add to it.

[Answer]: B

---

## Question 4: When to stop the agent loop
The agent must stop after 4 AI calls. Should it also stop if...?

**A.** The model gives a text answer (not asking for tools) (Recommended)  
**B.** Only after 4 AI calls, even if the model answered earlier  
**C.** The model asks for a tool that doesn't exist  
**D.** Other (please describe)

**Why A is recommended:** The normal flow is: model asks for tool → tool runs → model answers. If the model answers without asking for more tools, the conversation is done.

[Answer]: D - Stop when the model gives a text answer or when 4 AI calls have been made, even if there is no reply yet. If the reply is empty, return "Please contact the Finance team".

---

## Question 5: Tool call error handling
If a tool call fails (for example, the MCP server returns an error), what should the agent do?

**A.** Pass the error back to the model in the tool_reply, let the model see it and respond (Recommended)  
**B.** Stop immediately and return an error message  
**C.** Retry the tool call once  
**D.** Other (please describe)

**Why A is recommended:** `model_tools.py` already has `tool_reply(calls_and_results)` that accepts exceptions, and the model might be able to answer despite the error or explain what went wrong.

[Answer]: A

---

## Question 6: Order of steps in the response
The requirement says "steps in the order they happened." If the agent makes 2 AI calls and 1 tool call, what order?

**A.** AI call 1, tool call, AI call 2 (Recommended)  
**B.** All AI calls first, then all tool calls  
**C.** Group by type (all tools, then all AI)  
**D.** Other (please describe)

**Why A is recommended:** The test checks `kinds == ["ai", "tool", "ai"]`. The user sees what the desk did in time order: asked Gemini, called a tool, asked Gemini again.

[Answer]: A

---

## Assumptions

1. **Staff ID format is consistent:** All employee IDs follow the pattern of letter E followed by 3 digits (E001 to E999). The guard only needs to detect this pattern.

2. **Case-insensitive matching:** Since tests check both `E012` and `e012`, the guard will match staff IDs in any case.

3. **The asker's own ID is always valid:** The handler already checks the employee exists. If someone asks "Show me E017's claims" and they are E017, that's allowed.

4. **LangGraph version 1.2.16 API:** I'll use the StateGraph API as it existed in that version, with typed state classes and the standard compile/invoke pattern.

5. **Tool results are always JSON-serializable:** Since `call_tool()` returns JSON-parsed results, I can safely include them in the response.

6. **No streaming:** The agent runs the full conversation and returns the complete result. The chat page doesn't stream tokens.

