# Interactions

NullClaw provides built-in mechanisms for agents to present structured choices to the user.

## Interactive Choices

When an agent needs to ask the user a multiple-choice question, it can return a `<nc_choices>` block in its response. This allows the user to easily pick an option instead of typing out a full response.

### In the CLI (`nullclaw agent`)

When the CLI detects a `<nc_choices>` block from the agent:

- It strips the raw JSON block from the output.
- It displays the regular message text to the user.
- It renders the available choices as a numbered list.
- The user can then type the number of their desired choice (e.g. `1` or `2`) at the prompt.
- The CLI automatically translates that number into the choice's configured `submit_text` and sends it back to the agent on the next turn.
- Alternatively, the user can ignore the numbers and type out their own custom text or the label of the choice.

**Example**

```
> hello

Agent: Which configuration would you like to edit?

[1] Edit global config
[2] Edit workspace config
[3] Cancel

> 1
```

In this example, typing `1` will cause the CLI to send the `submit_text` associated with the "Edit global config" option to the agent on the next turn.

### In Telegram

For channels that support structured UI, such as Telegram, NullClaw automatically parses the `<nc_choices>` block and converts it into inline keyboard buttons beneath the message. Tapping a button sends the associated `submit_text` back to the bot.
