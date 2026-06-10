# Spec: `run_agent()`

**File:** `agent.py`
**Status:** Partially pre-filled — complete the two blank fields before implementing

---

## Purpose

Orchestrate a single conversational turn for the Plant Advisor agent. Given a user message and the conversation history, call the LLM with available tools, execute any tool calls the LLM requests, and return the final text response.

This is the core of what makes Plant Advisor an *agent* rather than a simple chatbot: the ability to decide which tools to call, use their results to inform its response, and loop until it has everything it needs.

---

## Input / Output Contract

**Inputs:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_message` | `str` | The user's current message |
| `history` | `list` | Gradio conversation history — list of `[user_msg, assistant_msg]` pairs |

**Output:** `str`

The agent's final text response for this turn. Should never be empty — if something goes wrong, return a user-readable fallback message.

---

## Design Decisions

*Read `specs/system-design.md` (especially the "How the Groq Tool Calling API Works" section) before reviewing these. Complete the two blank fields before writing any code.*

---

### Messages list structure

The messages list must start with the system prompt, then replay the conversation
history, then add the new user message. Gradio history is a list of `[user, assistant]`
pairs — convert each pair to two API-format dicts:

```python
messages = [{"role": "system", "content": SYSTEM_PROMPT}]

for user_msg, assistant_msg in history:
    messages.append({"role": "user", "content": user_msg})
    if assistant_msg:
        messages.append({"role": "assistant", "content": assistant_msg})

messages.append({"role": "user", "content": user_message})
```

---

### Initial LLM call

Pass the model, the messages list, the tool definitions, and `tool_choice="auto"`
so the LLM can decide whether to call a tool or respond directly:

```python
response = client.chat.completions.create(
    model=LLM_MODEL,
    messages=messages,
    tools=TOOL_DEFINITIONS,
    tool_choice="auto",
)
```

---

### Detecting tool calls in the response

The response object has a `choices` list. Index 0 gives the assistant message.
Check its `tool_calls` attribute — if it's truthy, the LLM wants to call tools:

```python
assistant_message = response.choices[0].message

if not assistant_message.tool_calls:
    # No tool calls — LLM has a final answer
    ...
```

---

### Appending the assistant message

When there are tool calls, append the full assistant message object to `messages`
**before** appending any tool results. The API requires this ordering — a tool
result message must immediately follow the assistant message that requested it:

```python
messages.append(assistant_message)  # must come first
```

---

### Executing and appending tool results

For each tool call, extract the name and arguments, call `dispatch_tool()`, and
append the result as a `"tool"` role message. The `tool_call_id` links this result
back to the specific tool call that requested it:

```python
for tool_call in assistant_message.tool_calls:
    tool_name = tool_call.function.name
    tool_args = json.loads(tool_call.function.arguments)
    tool_result = dispatch_tool(tool_name, tool_args)

    messages.append({
        "role": "tool",
        "tool_call_id": tool_call.id,
        "content": tool_result,
    })
```

---

### Loop termination conditions

*The loop should stop when: (a) the LLM returns a response with no tool calls, OR (b) the MAX_TOOL_ROUNDS limit is reached. Describe how you will detect each condition and what you will return in each case.*

```
(a) No tool calls: after each LLM call, inspect response.choices[0].message.tool_calls.
    If it is empty/None, the model has produced a final answer — return its .content
    (falling back to a fixed string if content is somehow empty).

(b) MAX_TOOL_ROUNDS reached: the tool-execution loop runs at most MAX_TOOL_ROUNDS times.
    If the model still wants tools after the final allowed round, I stop looping and make
    one last LLM call with tool_choice="none" to force a text answer from the context
    already gathered, then return that (or the fallback if empty).

Together these guarantee the function always returns a user-readable string and can
never loop forever, even if a tool keeps coming back empty and the model keeps retrying.
```

---

### Extracting the final text response

*Once the loop exits because there are no more tool calls, how do you extract the text content from the response object? What field holds the string you should return?*

```
The text lives at response.choices[0].message.content — a plain string. choices[0] is
the first (and only) completion, .message is the assistant message, and .content holds
the answer whenever there are no tool_calls. I return that string directly, guarding
against a None/empty value with a fallback so the function never returns "".
```

---

## Implementation Notes

*Fill this in after implementing and testing.*

**Trace of a working agent turn (what tools were called and in what order):**

```
Query: "How should I water my monstera this time of year?"
Round 1 tool calls: lookup_plant({'plant_name': 'monstera'}) AND
                    get_seasonal_conditions({})  — the model requested both in the
                    same assistant message (parallel tool calls)
Round 2: no tool calls — the model produced the final text answer
Final response: grounded watering advice for the monstera, connected to the current
                summer season (water more frequently, check soil every few days,
                watch for spider mites).
```

**What happens when you ask about a plant that isn't in the database?**

```
lookup_plant returns {"found": false, ...} with a guidance message. The agent
acknowledges it has no specific data for that plant, offers general care guidance for
the plant type, and points the user to a specialized source — without inventing
database-style specifics. Tested with "bird of paradise" and "string of pearls".
```

**One thing about the tool call API that surprised you:**

```
For a no-argument tool call, the model sometimes sends function.arguments as the JSON
string "null" rather than "{}". json.loads("null") returns None, which then crashed
dispatch_tool on None.get("season"). I had to coerce the parsed args to an empty dict
(json.loads(arguments or "{}") or {}) so a no-arg call is always a dict.
```
