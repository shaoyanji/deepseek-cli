# DeepSeek CLI

A comprehensive command-line interface for the DeepSeek API, supporting chat completions, FIM (Fill-In-the-Middle) code completion, model listing, balance checking, and an interactive TUI mode.

## Features

- **Interactive TUI**: Terminal interface with message history, slash commands, and session management
- **Chat Completions**: DeepSeek V4 models with configurable request parameters
- **FIM Completions**: Code completion with Fill-In-the-Middle support
- **Streaming**: Real-time streaming responses for both chat and FIM
- **Thinking Mode**: Support for DeepSeek's reasoning/thinking capabilities
- **JSON Mode**: Request a JSON object from the model
- **Tools**: Include function definitions and tool choices in chat requests
- **Beta Features**: Access to beta endpoints and prefix completion
- **Parameter Validation**: Comprehensive input validation with clear error messages
- **Multiple Output Formats**: Formatted responses, usage statistics, and raw JSON options
- **Multiple Modes**: Interactive TUI, single-turn prompts, stdin input, and history-based sessions

## Installation

### From Source

```bash
git clone https://github.com/shaoyanji/deepseek-cli.git
cd deepseek-cli
go build -o deepseek .
```

Run `./deepseek` or put the binary on your `PATH` to use the examples below.

### From Release Binaries

Download the appropriate binary for your platform from the [releases page](https://github.com/shaoyanji/deepseek-cli/releases).

### Using Taskfile

```bash
# Build for current platform
task build

# Build for all platforms
task build:all

# Build for specific platform
task build:linux:amd64
```

## Configuration

### Environment Variables

Set your DeepSeek API key as an environment variable:

```bash
export DEEPSEEK_API_KEY="your-api-key-here"
```

Optionally set a custom base URL. These environment variables are fallbacks for
empty `api_key` and `base_url` fields in the config file:

```bash
export DEEPSEEK_API_BASE="https://api.deepseek.com"
```

### Configuration File

The CLI supports an optional configuration file for API settings and chat/FIM defaults.

**Config file locations:**
- **Linux**: `$XDG_CONFIG_HOME/deepseek-cli/config.yaml` when `XDG_CONFIG_HOME` is set, otherwise `~/.config/deepseek-cli/config.yaml`
- **macOS**: `~/Library/Application Support/deepseek-cli/config.yaml`
- **Windows**: `%APPDATA%\deepseek-cli\config.yaml`

If `config.yaml` isn't found, the CLI also looks for `config.json` in the same directory.

### Creating a Config File

Run the following command to create a sample configuration file:

```bash
deepseek config init
```

This will create a sample config file at the appropriate location for your OS.

### Config File Structure

```yaml
# API settings
api_key: ""  # Your DeepSeek API key (can also be set via DEEPSEEK_API_KEY env var)
base_url: ""  # Custom base URL (optional; see Config Priority)

# Chat completion defaults
chat:
  model: "deepseek-v4-pro"  # Default model
  system: ""  # Default system message
  temperature: 1.0  # Sampling temperature (0.0 to 2.0)
  top_p: 1.0  # Nucleus sampling threshold (0.0 to 1.0)
  max_tokens: 0  # Maximum tokens to generate (0 = omit from chat flag requests)
  frequency_penalty: 0.0  # Frequency penalty (-2.0 to 2.0)
  presence_penalty: 0.0  # Presence penalty (-2.0 to 2.0)
  thinking: "enabled"  # Thinking mode: enabled or disabled
  reasoning_effort: "high"  # Reasoning effort: high or max
  stream: false  # Enable streaming by default
  include_usage: false  # Include usage info in streaming
  json_mode: false  # Enable JSON mode by default
  beta: false  # Use beta endpoint by default

# FIM completion defaults
fim:
  model: "deepseek-v4-pro"  # Default model for FIM
  max_tokens: 128  # Maximum tokens to generate (max 4096 for FIM)
  temperature: 0.2  # Sampling temperature (lower = more focused)
  top_p: 1.0  # Nucleus sampling threshold (0.0 to 1.0)
  frequency_penalty: 0.0  # Frequency penalty (-2.0 to 2.0)
  presence_penalty: 0.0  # Presence penalty (-2.0 to 2.0)
  stream: false  # Enable streaming by default
  include_usage: false  # Include usage info in streaming
  echo: false  # Echo back the prompt with completion
  beta: true  # Use beta endpoint by default for FIM
```

**Note:** For each of `chat` and `fim`, the CLI uses the built-in defaults for
the whole section if its `model` is missing or empty. If `model` is set, omitted
fields are not filled in from the built-in defaults; use the sample as a starting point.

### Config Priority

- **API key:** A non-empty `api_key` in the config file wins. Otherwise the CLI
  uses `DEEPSEEK_API_KEY`. There is no API key flag or built-in key.
- **Base URL:** A non-empty `--base-url` on `chat` or `fim` wins, followed by a
  non-empty `base_url` in the config file, then `DEEPSEEK_API_BASE`. If none is
  set, the CLI uses `https://api.deepseek.com`, or
  `https://api.deepseek.com/beta` when beta is enabled.
- **Chat and FIM request options:** Explicit flags override their configured
  defaults. There are no environment variable overrides for these options.

### Viewing Config Location

To see where your config file is located:

```bash
deepseek config
```

## Usage Modes

The DeepSeek CLI supports multiple usage modes for different workflows:

### Interactive TUI Mode (Default)

When you run `deepseek` with terminal input and no subcommand, prompt, or history
file, it launches the interactive terminal UI:

```bash
deepseek
```

The TUI requires an API key to start, but currently only adds submitted messages
to the local conversation; it does not send them to the API. Use `deepseek chat`
or single-turn mode for a model response. The TUI loads the last saved session
on startup if one exists; saving is manual.

**TUI Controls:**
- `Enter` - Submit a message or run a slash command
- `Esc` - Enter command mode by prefixing the input with `/`
- `Ctrl+C` - Quit (or cancel if streaming is active)
- `Ctrl+S` - Save the session
- `Ctrl+L` - Jump to the top of the viewport
- Up/Down - Recall previous input

Type `/help` to list slash commands. Use `/clear` to clear the conversation,
`/save` and `/restore` to save or restore a session, or `/exit` to quit.
The `/agent`, `/acme`, and `/yolo` commands change the displayed mode; they
do not run tools in the current TUI. The `/shell` and `/web` commands are
placeholders and do not execute commands or searches.

### Single-Turn Mode

For quick, one-off prompts without entering the TUI:

```bash
deepseek -p "What is the capital of France?"
# or
deepseek --prompt "Explain quantum computing"
```

### Stdin Mode

Pipe input to the CLI for scripting and automation:

```bash
echo "Write a haiku about coding" | deepseek
cat prompt.txt | deepseek
```

### History-Based Mode

Send a conversation history as one chat request:

```bash
deepseek --history session.json
```

The history file must contain a JSON array of messages in conversation order.
Add your new user message as the last item. This is not the TUI session file format.
```json
[
  {"role": "user", "content": "Hello"},
  {"role": "assistant", "content": "Hi there!"},
  {"role": "user", "content": "How are you?"}
]
```

## Usage

### Chat Completions

```bash
# Basic chat
deepseek chat --user "Hello, how are you?"

# With system message
deepseek chat --system "You are a helpful assistant" --user "Hello"

# With parameters
deepseek chat --user "Hello" --temperature 0.7 --max-tokens 100

# JSON mode
deepseek chat --json-mode --user "Return JSON data"

# Streaming
deepseek chat --stream --user "Tell me a story"

# With conversation history, supply messages in order as a JSON request
deepseek chat --json '{
  "model": "deepseek-v4-pro",
  "messages": [
    {"role": "system", "content": "You are helpful"},
    {"role": "user", "content": "Hi"},
    {"role": "assistant", "content": "Hello!"},
    {"role": "user", "content": "How are you?"}
  ]
}'

# Thinking mode
deepseek chat --thinking enabled --reasoning-effort high --user "Solve this problem"

# Beta prefix completion: the assistant prefix is the last message
deepseek chat --beta --user "Write a greeting" --assistant "Hello," --prefix-completion

# Tools
deepseek chat --tools '[{"type":"function","function":{"name":"weather","parameters":{"type":"object"}}}]' --user "What's the weather?"
```

### FIM Completions

```bash
# Basic FIM
deepseek fim --prompt "func main() {" --suffix "}"

# With parameters
deepseek fim --prompt "func main() {" --suffix "}" --max-tokens 128 --temperature 0.2

# Streaming FIM
deepseek fim --stream --prompt "func main() {"

# With echo
deepseek fim --echo --prompt "func main() {"
```

### Model Management

```bash
# List available models
deepseek models

# Get account balance
deepseek balance
```

### Configuration Management

```bash
# View config file location
deepseek config

# Create sample config file
deepseek config init
```

## Chat Completion Flags

### Input Flags

- `--system string` - System message content
- `--user string` - User message content
- `--assistant string` - Assistant message content, appended after the user message
- `--json string` - Raw JSON request body (bypasses request-building flags)

The message flags each accept one value; repeating one keeps only the last
value. Messages are always sent in system, user, assistant order regardless
of flag order. Use `--json` or root-level `--history` for more turns.

### Model & Thinking

- `--model string` - Model to use (default: deepseek-v4-pro)
- `--thinking string` - Thinking mode: enabled/disabled (default: enabled)
- `--reasoning-effort string` - Reasoning effort: high/max (default: high)

### Sampling Parameters

- `--temperature float` - Sampling temperature (0.0 to 2.0, default: 1.0)
- `--top-p float` - Nucleus sampling threshold (0.0 to 1.0, default: 1.0)
- `--max-tokens int` - Maximum tokens to generate (0 = omit the request field)
- `--frequency-penalty float` - Frequency penalty (-2.0 to 2.0, default: 0.0)
- `--presence-penalty float` - Presence penalty (-2.0 to 2.0, default: 0.0)

### Output Format

- `--json-mode` - Request JSON content (`response_format: json_object`); formatted output may also include usage statistics
- `--cache` - Show prompt cache hit and miss token counts when usage is returned for a formatted, non-streaming response (off by default)
- `--stop strings` - Stop sequences (up to 16 strings)

### Streaming

- `--stream` - Enable streaming responses
- `--include-usage` - Include usage info in streaming responses

### Tools

- `--tools string` - Tools JSON array
- `--tool-choice string` - Tool choice: none, auto, required, or JSON for function

### Logprobs

- `--logprobs` - Return log probabilities
- `--top-logprobs int` - Number of top log probabilities to return (0-20)

### Beta Features

- `--beta` - Use the beta endpoint by default (see Config Priority for base URL overrides)
- `--prefix-completion` - Mark the `--assistant` message as a prefix; use with `--beta`

### Other

- `--base-url string` - Override base URL for this request

## FIM Completion Flags

- `--json string` - Raw JSON request body (bypasses request-building flags)
- `--prompt string` - Code prefix before cursor (required unless using `--json`)
- `--suffix string` - Code suffix after cursor
- `--model string` - Model to use for FIM (default: deepseek-v4-pro)
- `--max-tokens int` - Maximum tokens to generate (max 4096 for FIM, default: 128)
- `--temperature float` - Sampling temperature (default: 0.2)
- `--top-p float` - Nucleus sampling threshold (default: 1.0)
- `--frequency-penalty float` - Frequency penalty (-2.0 to 2.0)
- `--presence-penalty float` - Presence penalty (-2.0 to 2.0)
- `--stop strings` - Stop sequences (up to 16 strings)
- `--stream` - Enable streaming responses
- `--include-usage` - Include usage info in streaming responses
- `--echo` - Echo back the prompt with completion
- `--logprobs int` - Return log probabilities (0-20)
- `--beta` - Use the beta endpoint by default (enabled for FIM with built-in defaults)
- `--base-url string` - Override base URL for this request

## Response Format

### Non-Streaming Responses

The CLI formats responses for readability:

```
Response content here

[finish_reason: stop]

[usage: prompt_tokens=10, completion_tokens=20, total_tokens=30]
```

### Streaming Responses

**Important**: When using `--stream`, the CLI does **NOT** output pure JSON. Instead, it:

1. **Parses SSE chunks** from the API (format: `data: {...}`)
2. **Extracts content** from each JSON chunk in real-time
3. **Outputs plain text content** as it's generated
4. **Displays metadata** (finish_reason, usage) when returned by the API

**Streaming output format:**

```
Streaming content appears here as it's generated...
[finish_reason: stop]
[usage: prompt_tokens=10, completion_tokens=20, total_tokens=30]
```

### SSE Format (Internal)

The API returns Server-Sent Events (SSE) when streaming is enabled. Each chunk is a JSON object prefixed with `data:`:

```
data: {"choices":[{"delta":{"content":"Hello"}}]}
data: {"choices":[{"delta":{"content":" world"}}]}
data: [DONE]
```

The CLI parses these SSE chunks internally and outputs the extracted content and
any metadata as they arrive.

### Raw JSON Mode

Use `--json` with `chat` or `fim` to supply the whole request body and print the raw
API response without CLI formatting. Endpoint options such as `--base-url` and
`--beta` still apply. To request SSE in this mode, put `"stream": true` in the
JSON body; the raw stream is buffered and printed after the response completes.
For real-time text output, use `--stream` with the individual request flags instead.

## Examples

### Simple Chat

```bash
export DEEPSEEK_API_KEY="your-key"
deepseek chat --user "What is the capital of France?"
```

### Code Completion

```bash
deepseek fim --prompt "func add(a, b int) int {" --suffix "}"
```

### Streaming with Usage

```bash
deepseek chat --stream --include-usage --user "Write a short poem"
```

### JSON Mode

```bash
deepseek chat --json-mode --user "Return a JSON object with name and age fields"
```

## Development

### Building

```bash
# Build for current platform
go build -o deepseek

# Build with optimization
go build -ldflags="-s -w" -o deepseek

# Using Taskfile
task build
```

### Testing

```bash
# Run tests
go test ./...

# Test with validation
DEEPSEEK_API_KEY=test deepseek chat --thinking invalid --user "test"
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For issues and questions:

- GitHub Issues: [https://github.com/shaoyanji/deepseek-cli/issues](https://github.com/shaoyanji/deepseek-cli/issues)
- DeepSeek API Docs: [https://api-docs.deepseek.com/](https://api-docs.deepseek.com/)

## Acknowledgments

- Built with [Cobra](https://github.com/spf13/cobra) for CLI framework
- TUI powered by [Bubble Tea](https://github.com/charmbracelet/bubbletea)
- Styling with [Lipgloss](https://github.com/charmbracelet/lipgloss)
- Powered by [DeepSeek API](https://api.deepseek.com/)
