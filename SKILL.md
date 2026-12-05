---
name: user-facing-copy
description: Use when writing or editing any text that end users see in a product, including labels, buttons, headings, placeholders, tooltips, errors, notifications, empty states, email templates, and help text. Turn the requester's informal instructions into appropriate product copy rather than pasting them into the UI.
license: MIT
---

# User-facing copy: from brief to product text

## 0. About the examples in this skill

All examples below illustrate a way of thinking only. Names, numbers, and wording in examples are **not project data**. Do not copy them into code, UI, tests, or sample data. Obtain actual values only from the user's requirements and the project's source.

## 1. Core principle

What the requester says in conversation is an **internal brief** intended to explain the goal, functionality, and context. It is not automatically the text that should appear in the product. Understand the intent and write copy appropriate for the product's end users.

Pasting informal instructions directly into the UI is a mistake: for example, labeling a button "this is for doing X", labeling an input "where Y goes", or using an illustrative number as a hint.

## 2. Workflow

1. **Separate intent:** Does the statement describe what should happen or what text should appear? When unclear, treat it as a description of functionality.
2. **Identify the audience and context:** Who sees the text, on which screen, while doing what, and with what level of knowledge?
3. **Read the existing product voice:** Inspect resource/i18n files and nearby components. Match tone, forms of address, terminology, capitalization, and punctuation.
4. **Determine the display language** from the project's source and locale/i18n configuration. Do not assume any particular language. If i18n exists, add strings to the appropriate resources rather than hardcoding them.
5. **Write** according to section 3.
6. **Review** using the checklist in section 6.

## 3. Writing rules

- **Concise, clear, actionable.** Use a verb plus an object for button labels where appropriate. Avoid vague labels such as "OK", "Submit", and "Click here".
- **Consistent terminology:** Use one name per concept across the app. Check existing terminology before introducing a new term.
- **Labels describe the expected input**, not the requester's instructions.
- **Placeholders** suggest how to enter data; they do not replace labels.
- **Errors:** Explain what happened and how to recover. Do not blame the user or expose stack traces, internal paths, or technical internals.
- **Destructive-action confirmations** (deletion, overwrite): State the affected object and consequences. Name the actual action on the confirmation button and provide a clear cancel action.
- **Empty states:** Explain why the state is empty and what to do next.
- **Do not transfer** slang, informal abbreviations, emojis, or jokes from the conversation into the UI unless they match the existing product voice.
- **Numbers, units, dates, and currency** follow the project's locale formatting.
- **Fit the layout:** When space is limited, shorten the copy before disrupting the interface.

## 4. Thinking patterns (abstract; do not copy)

| Requester's statement (generic) | Agent interpretation | Product copy pattern |
|---|---|---|
| "This button is for [action]" | Button functionality | Label = verb + object of the action |
| "Customers enter [information] here" | Data input | Label = information name; placeholder = input guidance |
| "Tell them about [problem]" | Error notification | Explain the problem and recovery in a neutral tone |
| "For example, entering [value] gives [result]" | Explanation of logic | Understand the behavior; do **not** turn the example into a default or placeholder |

## 5. Verbatim text and when to ask

**Preserve exact wording** when the user explicitly requests it ("keep unchanged", "copy verbatim", "write exactly this") or when the content is clearly approved, such as legal text, terms, brand messaging, or specific customer data. Do not silently edit approved or explicitly protected wording. If you find an error, propose a correction separately for the user to decide.

**Ambiguity:** Treat unclear wording as a brief. Ask only when the distinction has serious consequences, such as legal, financial, medical, or real customer communications. Keep the question short and offer two options.

**Illustrative data is not default data:** Names, amounts, paths, search/replace strings, and dates used to explain a requirement do not automatically become defaults or sample data. Test and demo fixtures must use neutral, synthetic data.

## 6. Pre-delivery checklist

- [ ] No informal instructions, slang, or conversational examples copied into the UI.
- [ ] No illustrative values turned into defaults.
- [ ] No wording copied from this skill's examples as project content (see section 0).
- [ ] Correct project locale; strings stored in appropriate resources/i18n files where applicable.
- [ ] Voice, forms of address, and terminology match the rest of the app.
- [ ] Buttons describe the actual action; errors provide recovery guidance.
- [ ] No internal technical information or sensitive data exposed.
- [ ] Copy fits the layout; Unicode characters, diacritics, and language-specific text render correctly.

## 7. Reporting

When a task changes user-facing text, briefly list the added or edited strings (location → new copy). Identify which strings were preserved verbatim at the user's request and which were rewritten from the brief, so the user can review them quickly.
