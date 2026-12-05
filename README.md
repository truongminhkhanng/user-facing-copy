# user-facing-copy

An AI agent skill that turns informal briefs into clear, professional product copy. It follows the product’s audience, voice, terminology, and locale, and can be used with any language or region.

[Open or download SKILL.md](https://github.com/truongminhkhanng/user-facing-copy/blob/skills/user-facing-copy/SKILL.md)

## When to use it

- **Interface copy** for buttons, headings, field labels, placeholders, and tooltips.
- **Feedback and recovery** for validation errors, notifications, empty states, and confirmations.
- **Customer-facing content** for in-app help and product emails.

## How it works

1. Read the brief to understand what the user needs to do or know.
2. Check surrounding screens and translation resources for the product’s voice, terminology, and display language.
3. Write copy that fits the interface and gives users a clear next step. Use the project’s translation resources when available.
4. Review the result for readability, locale formatting, and consistency. Preserve wording the requester has explicitly approved.

## Examples

| Informal brief | Example product copy |
| --- | --- |
| “This button lets them export the order list.” | **Export orders** |
| “Tell them the file is too large and they need to try another one.” | **This file is too large. Choose a smaller file and try again.** |
| “If there are no saved searches, let them start one.” | **No saved searches yet. Run a search to get started.** |

These examples illustrate the approach. Use the terminology, limits, and actions confirmed in your own project.

## Use it with an AI agent

1. Download the original [`SKILL.md`](https://raw.githubusercontent.com/truongminhkhanng/user-facing-copy/refs/heads/skills/user-facing-copy/SKILL.md).
2. If your agent supports skills, put the file in a skill folder named `user-facing-copy` using your agent’s setup instructions. You can also attach the file to a task and ask the agent to follow it.
3. Give the agent the screen or flow, your brief, and the relevant product context. Include the target locale if it is unclear from the project.

**Example prompt**

> Use the user-facing-copy skill to write the empty state and primary button for the saved searches screen. Follow the terminology and tone already used in the product. Use the screen’s configured locale.

## Compatibility

The skill is a Markdown file. Installation and automatic discovery depend on the agent. Compatibility has not been verified across all AI agents.

## License

[MIT](LICENSE)
