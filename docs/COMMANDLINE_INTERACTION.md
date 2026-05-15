# Command Line Interactions

Nullclaw supports dynamic, text-based interactive choices directly in the session history. An agent might prompt you with a series of options by outputting an `<nc_choices>` block, and you can programmatically select an option by responding with an `<nc_answer>` block.

## Choices Output by Agent
The agent may prompt you with choices using the `<nc_choices>` tag at the end of its response. This block contains JSON specifying the available options, their labels, and the text that should be submitted when an option is chosen.

**Example Agent Output:**
```
I can help with that. Which persona would you like me to adopt?

<nc_choices>
{
  "v": 1,
  "options": [
    {
      "id": "red_hat_bot",
      "label": "Red Hat Bot",
      "submit_text": "Let's lean into the Red Hat theme. Call yourself 'Shadowman'."
    },
    {
      "id": "classic_ai",
      "label": "Classic AI",
      "submit_text": "Just be a helpful assistant named 'Nexus'."
    },
    {
      "id": "custom",
      "label": "Something else...",
      "submit_text": "I have a completely different idea."
    }
  ]
}
</nc_choices>
```

## Answering Choices
You can answer the prompt programmatically by supplying an `<nc_answer>` block containing the `answer_id` corresponding to the option's `id`. When running the agent CLI with a session where a choice was presented, you can pass this as your message using `-m`.

**Example User Input:**
```bash
nullclaw agent -s [your_session_id] -m '<nc_answer>{"answer_id": "red_hat_bot"}</nc_answer>'
```

### How It Works
When the `nullclaw agent` reads the `<nc_answer>` block:
1. It scans the conversation history to find the most recent message from the agent containing an `<nc_choices>` block.
2. It looks up the provided `answer_id` ("red_hat_bot") within those choices.
3. It replaces the `<nc_answer>` block in your message with the corresponding `submit_text` ("Let's lean into the Red Hat theme. Call yourself 'Shadowman'."). If `submit_text` is omitted in the choice configuration, it falls back to the `label`.

This replacement happens automatically before the prompt is sent to the LLM, making the underlying LLM interaction seamless and fully contextualized. You can also mix text and answers:

```bash
nullclaw agent -s [your_session_id] -m 'Actually, <nc_answer>{"answer_id": "red_hat_bot"}</nc_answer> and also use a friendly tone.'
```
