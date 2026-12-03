# The Gemma 4 Developer Agent

The Gemma 4 Developer Agent is an autonomous software engineering agent configuration focused on resolving repository issues quickly and precisely.

The agent uses the `gemma-4-31b-it-qat-w4a16-ct` model and provides tools for running commands, reading and editing files, inspecting repository status and code relationships, searching similar code, and submitting patches.

## Configuration

- `agent.yaml` - Defines the agent model, system prompt, tools, and generation configuration.
- `prompts/system.md` - Defines the agent's autonomous engineering workflow and instructions.
- `configs/sampling.yaml` - Controls text generation settings such as temperature and token limits.
- `eval_config.yaml` - Defines evaluation limits for execution time, tool calls, turns, and overall duration.

## Agent Workflow

The agent is designed to:

1. Identify the relevant files and errors from the problem statement.
2. Inspect only the code needed to understand the issue.
3. Apply the smallest complete source-code fix.
4. Run a narrowly targeted test.
5. Submit the resulting patch.

It prefers targeted validation over broad test-suite runs and avoids unrelated refactoring or test-file changes.

## Generation Settings

The default configuration uses:

- Temperature: `0.2`
- Top-p: `0.95`
- Maximum output: `8192` tokens
- Thinking budget: `4096` tokens
- Thinking output: enabled

## Evaluation Limits

The evaluation configuration allows:

- `240` seconds per evaluation
- `40` tool calls
- `8` minutes total
- `80` turns

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
