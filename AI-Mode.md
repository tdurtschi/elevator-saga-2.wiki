# AI / Prompt Mode

Elevator Saga 2 supports generating the javascript program using plain text prompts.

Prompt mode is a great way to experiment with various prompts to try and get the best possible output from the AI model.

## Prerequisites

Elevator Saga requires an WebLLM-compatible system for AI functionality. This means the AI model runs locally in the player's browser. Depending on your machine specs, it may take a while to complete requests.

## AI Setup

To enable AI features, click "Enable AI" in the top right of the screen. The page will reload and you should see new tabs for system instructions and your prompt, as well as "settings" and "generate" buttons.

When the player first clicks the "Generate Code" button, a prompt will appear for API settings. This can also be accessed via the "AI Settings" button in the UI.

## How it works

When you submit a plain text prompt, Elevator Saga will send your prompt along with a markdown file containing API docs and other instructions to the AI model. Then, it will replace the code in the editor with the results from the model.

## Instructions (Advanced)

The AI model is supplied a "system prompt", in other words, instructions on how to turn your prompt into a valid javascript program. Players do not need to edit this, but it can be edited via the "AI Instructions" tab.

## The generated code is bad!

- Try rephrasing or rewording your prompt.
- Use specific language from the API docs.
- Try another model.