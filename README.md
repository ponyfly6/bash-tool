# bash-tool

> A powerful and flexible bash tool for AI agents — seamlessly integrates with [AI SDK](https://ai-sdk.dev/) to enable agents to execute commands, read and write files, and interact with the filesystem.

## Features

- **🔒 Secure Sandboxing**: Execute commands safely in isolated environments
- **📁 File Operations**: Read and write files with automatic directory creation
- **🚀 Flexible Backends**: Choose between lightweight `just-bash` or full VM support with `@vercel/sandbox`
- **🔄 Persistent Sessions**: Maintain sandbox state across serverless invocations
- **🛡️ Command Interception**: Monitor and modify commands before/after execution
- **🧩 Extensible**: Custom sandbox implementations and Skills support
- **🎯 AI SDK Native**: Designed for seamless integration with AI SDK agents

## Installation

```bash
npm install bash-tool just-bash
```

**Backend Options:**

- **`just-bash`** (default): Lightweight bash execution for simple tasks
- **`@vercel/sandbox`**: Full VM support for complex workflows requiring complete isolation

For full VM capabilities, install [`@vercel/sandbox`](https://vercel.com/docs/vercel-sandbox):

```bash
npm install @vercel/sandbox
```

## Quick Start

### Basic Usage

```typescript
import { createBashTool } from "bash-tool";
import { ToolLoopAgent, stepCountIs } from "ai";

// Create sandbox with initial files
const { tools } = await createBashTool({
  files: {
    "src/index.ts": "export const hello = 'world';",
    "package.json": '{"name": "my-project"}',
  },
});

// Initialize agent with bash tool
const agent = new ToolLoopAgent({
  model: yourModel,
  tools,
  stopWhen: stepCountIs(20),
});

// Let the agent work with the project
const result = await agent.generate({
  prompt: "Analyze the project structure and create a summary report",
});
```

### Use Only the Bash Tool

For analysis-focused agents, you can provide just the bash tool:

```typescript
const { tools } = await createBashTool();
const agent = new ToolLoopAgent({
  model: yourModel,
  tools: { bash: tools.bash },  // Only bash, no file operations
});
```

## Available Tools

The `createBashTool` function returns a `tools` object containing three tools:

### `bash`

Execute bash commands in the sandbox environment. This is the primary tool for most agents.

**Input:**
- `command` (string): The bash command to execute

**Output:**
- `stdout` (string): Standard output from the command
- `stderr` (string): Standard error from the command
- `exitCode` (number): Exit code of the command

**Example:**
```typescript
const result = await tools.bash.execute({
  command: "ls -la /workspace"
});
// Returns: { stdout: "...", stderr: "", exitCode: 0 }
```

### `readFile`

Read the contents of a file from the sandbox.

**Input:**
- `path` (string): The path to the file to read

**Output:**
- `content` (string): The file contents

**Example:**
```typescript
const result = await tools.readFile.execute({
  path: "/workspace/package.json"
});
// Returns: { content: '{"name":"my-project"}' }
```

### `writeFile`

Write content to a file in the sandbox. Parent directories are created automatically if they don't exist.

**Input:**
- `path` (string): The path where the file should be written
- `content` (string): The content to write to the file

**Output:**
- `success` (boolean): `true` if the write succeeded

**Example:**
```typescript
const result = await tools.writeFile.execute({
  path: "/workspace/src/utils.ts",
  content: "export const add = (a: number, b: number) => a + b;"
});
// Returns: { success: true }
```

## Advanced Usage

### Upload Local Directory

Upload files from your local filesystem to the sandbox:

```typescript
const { tools } = await createBashTool({
  uploadDirectory: {
    source: "./my-project",
    include: "**/*.{ts,json,md}",  // Optional glob filter
  },
});
```

### Use @vercel/sandbox for Full VM

For complete isolation and advanced capabilities:

```typescript
import { Sandbox } from "@vercel/sandbox";

const sandbox = await Sandbox.create();

// Files are written to ./workspace by default
const { tools } = await createBashTool({
  sandbox,
  files: {
    "index.ts": "console.log('hello');",
  },
});
```

### Persistent Sandbox Across Invocations

Maintain sandbox state across serverless function calls:

```typescript
import { Sandbox } from "@vercel/sandbox";

// First invocation: create sandbox and store the ID
const newSandbox = await Sandbox.create();
const sandboxId = newSandbox.sandboxId;

// Store sandboxId in database, session, or return to client
// ...

// Subsequent invocations: reconnect to existing sandbox
const existingSandbox = await Sandbox.get({ sandboxId });
const { tools } = await createBashTool({ sandbox: existingSandbox });

// All previous files and state are preserved
```

### Custom just-bash Configuration

Configure the lightweight bash backend:

```typescript
import { Bash } from "just-bash";

const sandbox = new Bash({ cwd: "/app" });
const { tools } = await createBashTool({
  sandbox,
  destination: "/app",  // Files will be written to /app
});
```

### Command Interception

Monitor and modify commands before and after execution:

```typescript
const { tools } = await createBashTool({
  onBeforeBashCall: ({ command }) => {
    console.log("Executing:", command);

    // Optionally modify or block commands
    if (command.includes("rm -rf /")) {
      return { command: "echo 'Blocked dangerous command'" };
    }
  },
  onAfterBashCall: ({ command, result }) => {
    console.log(`Command exited with code: ${result.exitCode}`);

    // Optionally modify the result
    return {
      result: {
        ...result,
        stdout: result.stdout.trim(),
      }
    };
  },
});
```

### Custom Sandbox Implementation

Implement your own sandbox backend:

```typescript
import { createBashTool, Sandbox } from "bash-tool";

const customSandbox: Sandbox = {
  async executeCommand(command) {
    // Your custom execution logic
    return { stdout: "", stderr: "", exitCode: 0 };
  },
  async readFile(path) {
    // Your custom file reading logic
    return "";
  },
  async writeFiles(files) {
    // files is Array<{path, content}>
    // Your custom file writing logic
  },
};

const { tools } = await createBashTool({ sandbox: customSandbox });
```

## Skills (Experimental)

[Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) are modular capabilities that extend agent functionality. Each skill is a directory containing a `SKILL.md` file with instructions and optional scripts.

### Using Skills

```typescript
import {
  experimental_createSkillTool as createSkillTool,
  createBashTool,
} from "bash-tool";
import { ToolLoopAgent } from "ai";

// Discover skills and get files to upload
const { skill, files, instructions } = await createSkillTool({
  skillsDirectory: "./skills",
});

// Create bash tool with skill files and instructions
// A bash tool is optional if your skill only has a SKILL.md file
const { tools } = await createBashTool({
  files,
  extraInstructions: instructions,
});

// Use both tools with an agent
const agent = new ToolLoopAgent({
  model,
  tools: { skill, ...tools },
});
```

[Full Example](./examples/skills-tool/) and explore [Skills.sh](https://skills.sh/) for a directory of publicly available skills.

### Skill Directory Structure

```text
skills/
├── csv/
│   ├── SKILL.md         # Required: instructions with YAML frontmatter
│   └── scripts/         # Optional: scripts the agent can run
│       ├── analyze.sh
│       └── filter.sh
└── text/
    ├── SKILL.md
    └── scripts/
        └── search.sh
```

See the [example skills](./examples/skills-tool/skills/) for a complete reference.

## Configuration Options

### createBashTool Options

| Option | Type | Description |
|--------|------|-------------|
| `files` | `Record<string, string>` | Initial files to create in the sandbox |
| `uploadDirectory` | `{ source: string, include?: string }` | Upload local directory to sandbox |
| `sandbox` | `Sandbox` | Custom sandbox instance |
| `destination` | `string` | Directory path for file operations |
| `onBeforeBashCall` | `(context) => context?` | Intercept commands before execution |
| `onAfterBashCall` | `(context) => context?` | Intercept results after execution |
| `extraInstructions` | `string` | Additional instructions for the agent |

## AI Agent Instructions

For detailed guidance on building AI agents with bash-tool, refer to `AGENTS.md`:

```bash
cat node_modules/bash-tool/dist/AGENTS.md
```

## Use Cases

- **Code Analysis**: Let agents analyze codebases, run tests, and generate reports
- **Project Automation**: Automate build processes, linting, and deployment workflows
- **Development Workflows**: Assist with file operations, code generation, and refactoring
- **Data Processing**: Execute scripts to transform and analyze data
- **System Administration**: Safely run administrative tasks in isolated environments

## License

MIT © [Vercel, Inc.](https://vercel.com)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

- Report bugs: [GitHub Issues](https://github.com/vercel-labs/bash-tool/issues)
- Questions: [GitHub Discussions](https://github.com/vercel-labs/bash-tool/discussions)
- Documentation: [AI SDK Docs](https://ai-sdk.dev/)
