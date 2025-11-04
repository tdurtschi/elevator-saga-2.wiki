# AI / Prompt Mode

Elevator Saga 2 supports generating the javascript program using plain text prompts.

Prompt mode is a great way to experiment with various prompts to try and get the best possible output from the AI model.

## Prerequisites

- OpenAI-compatible chat completion API

Unfortunately, Elevator Saga 2 does not include the LLM. One way to solve this dependency is to run the app on your local machine along with [LocalAI](https://localai.io/). 

If you run LocalAI, these environment variables may be useful depending on your setup:
```sh
LOCALAI_CORS=true 
LOCALAI_CORS_ALLOW_ORIGINS="*"
```

## AI Setup

When the player first clicks the "Generate Code" button, a prompt will appear for API settings. This can also be accessed via the "AI Settings" button in the UI.

## How it works

When you submit a plain text prompt, Elevator Saga will send your prompt along with a markdown file containing API docs and other instructions to the AI model. Then, it will replace the code in the editor with the results from the model.

_note: Elevator Saga uses the same seed for every AI request. This should ensure that you get the same code result if you generate twice from the exact same prompt._

## The generated code is bad!

- Try rephrasing or rewording your prompt. 
- Use specific language from the API docs. 

- Try another model. I recommend `huggingfacetb_smollm3-3b` as a small model which is very fast on my 24GB Mac Mini M4 and was able to produce valid programs.