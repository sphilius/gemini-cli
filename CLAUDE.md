# Gemini CLI - AI Assistant Development Guide

This file provides guidance for AI assistants (like Claude) working on the Gemini CLI codebase. It contains architectural context, development practices, and project-specific conventions.

---

## Project Overview

**Gemini CLI** is Google's official command-line interface for interacting with Gemini AI models. It enables developers to leverage Gemini's capabilities directly from the terminal for code analysis, generation, automation, and workflow enhancement.

**Key Capabilities:**
- Query and edit codebases within Gemini's 1M+ token context window
- Generate applications from PDFs, sketches, or other multimodal inputs
- Automate operational tasks (PR queries, git operations, etc.)
- Connect to tools and MCP servers for extended functionality
- Ground queries with Google Search integration

**Current Version:** 0.1.10
**Repository:** https://github.com/google-gemini/gemini-cli
**License:** Apache 2.0
**Node.js:** >=20.0.0 required

---

## Architecture

### Package Structure

This is an **npm workspace monorepo** with the following packages:

#### 1. `packages/cli` - Frontend (User Interface)
- **Purpose:** Terminal-based UI using React + Ink
- **Responsibilities:**
  - Input processing and command parsing
  - Display rendering with syntax highlighting
  - Theme and visual customization
  - History management
  - User interaction and prompts
- **Key Dependencies:** React 19, Ink 6, highlight.js, yargs
- **Main Entry:** `dist/index.js`

#### 2. `packages/core` - Backend (Business Logic)
- **Purpose:** Core orchestration and API communication
- **Responsibilities:**
  - Gemini API client management
  - Tool registration and execution
  - MCP server integration
  - Prompt construction and context management
  - State management for conversations
  - Telemetry and logging
- **Key Dependencies:** @google/genai, @modelcontextprotocol/sdk, OpenTelemetry
- **Main Entry:** `dist/index.js`

#### 3. `packages/nofrills-cli`
- Demo/placeholder package

### Interaction Flow

```
User Input (Terminal)
    ↓
packages/cli (React/Ink UI)
    ↓
packages/core (Request Processing)
    ↓
Gemini API (via @google/genai)
    ↓ (may request tool use)
Tool Execution (packages/core/src/tools/)
    ↓ (confirmation if needed)
User Approval (packages/cli)
    ↓
Tool Result → Gemini API → Final Response
    ↓
packages/cli (Display to User)
```

---

## Development Workflow

### Building and Running

Before submitting changes, **ALWAYS** run the full preflight check:

```bash
npm run preflight
```

This runs: clean, install, format, lint, build, typecheck, and all tests.

**Individual Commands:**
```bash
npm install          # Install dependencies
npm run build        # Build all packages
npm run build:all    # Build including sandbox container
npm start            # Run the CLI from source
npm run debug        # Run with Node debugger
npm test             # Run unit tests
npm run test:e2e     # Run integration tests
npm run lint         # ESLint check
npm run format       # Prettier formatting
npm run typecheck    # TypeScript type checking
```

**Development Setup:**
- Development: Use Node.js `~20.19.0` (use nvm for version management)
- Production: Any Node.js `>=20` is acceptable

### Testing

**Framework:** Vitest (not Jest)

**Test Structure:**
- Co-located test files: `*.test.ts` for logic, `*.test.tsx` for React components
- 102+ test files covering core and CLI packages
- Integration tests in `/integration-tests/` directory

**Key Testing Conventions:**
```typescript
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';

describe('MyComponent', () => {
  beforeEach(() => {
    vi.resetAllMocks();
  });

  afterEach(() => {
    vi.restoreAllMocks();
  });

  it('should do something', () => {
    // Test implementation
  });
});
```

**Mocking:**
- Use `vi.mock()` for ES modules
- Use `vi.hoisted()` for mock functions needed before imports
- Mock at top of file for critical dependencies (os, fs, path)
- Use `vi.spyOn(object, 'method')` for spying

**React Component Testing:**
- Use `render()` from `ink-testing-library`
- Assert with `lastFrame()`
- Wrap in necessary Context Providers
- Mock child components and hooks

See `GEMINI.md` for detailed testing guidelines.

---

## Code Style and Conventions

### TypeScript Best Practices

**✅ DO:**
- Use plain objects with TypeScript interfaces/types
- Prefer ES module syntax (`import`/`export`) for encapsulation
- Use `unknown` instead of `any` when type is uncertain
- Leverage array operators (`.map()`, `.filter()`, `.reduce()`)
- Write functional components with Hooks (no classes)
- Keep render functions pure and side-effect-free

**❌ DON'T:**
- Use JavaScript classes (prefer plain objects)
- Use `any` type (use `unknown` and type narrowing)
- Use type assertions without caution
- Mutate state directly (always use immutable patterns)
- Call Hooks conditionally or in loops
- Perform side effects during rendering

### React Guidelines

**Component Structure:**
```typescript
// Use functional components with Hooks
function MyComponent({ prop1, prop2 }: Props) {
  const [state, setState] = useState(initialValue);

  useEffect(() => {
    // Side effects here, not in render
    return () => {
      // Cleanup
    };
  }, [dependencies]);

  return <Box>{/* JSX */}</Box>;
}
```

**Important Rules:**
- Never mutate state: `setState(newValue)`, not `state.x = newValue`
- Include all dependencies in `useEffect` arrays
- Avoid `useEffect` for derived state (compute during render)
- Use refs (`useRef`) only when necessary (focus, DOM, non-React libs)
- Prefer composition over large monolithic components
- Optimize for concurrent rendering (functional state updates)
- **Avoid premature optimization:** No `useMemo`, `useCallback`, `React.memo` (React Compiler handles it)

See full React guidelines in `GEMINI.md`.

### Comments Policy

- **Only write high-value comments** that explain WHY, not WHAT
- Avoid talking to the user through code comments
- Code should be self-documenting with clear naming

### Naming Conventions

- Use **hyphens** in flag names: `--my-flag` (not `--my_flag`)
- Use **camelCase** for variables and functions
- Use **PascalCase** for types, interfaces, and components

---

## Key Features and Components

### Tools System

Located in `packages/core/src/tools/`, tools extend Gemini's capabilities:

**File System:**
- `read-file.ts` - Single file reading
- `read-many-files.ts` - Bulk file reading with filtering
- `write-file.ts` - File creation/modification
- `edit.ts` - Precise file editing
- `glob.ts` - Pattern-based file discovery
- `grep.ts` - Content search
- `ls.ts` - Directory listing

**Execution:**
- `shell.ts` - Shell command execution with safety checks

**Web:**
- `web-fetch.ts` - HTTP requests and page fetching
- `web-search.ts` - Google Search integration

**Context:**
- `memoryTool.ts` - Persistent AI memory management

**Integration:**
- `mcp-client.ts` - Model Context Protocol client
- `mcp-tool.ts` - MCP tool wrapper

**Registry:**
- `tool-registry.ts` - Central tool management
- `tools.ts` - Tool definitions and interfaces

### Configuration System

**Settings Files** (precedence: CLI args > env vars > system > project > user > defaults):

1. **User:** `~/.gemini/settings.json`
2. **Project:** `<project>/.gemini/settings.json`
3. **System:** `/etc/gemini-cli/settings.json` (Linux) or equivalent

**Key Settings:**
- `contextFileName` - GEMINI.md file names (string or array)
- `coreTools` - Whitelist of allowed tools
- `excludeTools` - Blacklist of tools to exclude
- `autoAccept` - Auto-execute safe tools (default: false)
- `theme` - Visual theme selection
- `sandbox` - Sandboxing mode (false | "docker" | "podman" | true)
- `fileFiltering.respectGitIgnore` - Honor .gitignore (default: true)
- `mcpServers` - MCP server configurations

**Environment Variables:**
- `GEMINI_API_KEY` - Gemini API key
- `GOOGLE_API_KEY` - Vertex AI API key
- `GOOGLE_GENAI_USE_VERTEXAI` - Use Vertex AI (true/false)
- `GEMINI_SANDBOX` - Sandbox mode override
- `GOOGLE_CLOUD_PROJECT` - GCP project ID

### Sandboxing

Multiple isolation mechanisms for secure tool execution:

**macOS Seatbelt:**
- Profiles: `{permissive,restrictive}-{open,closed,proxied}`
- Custom profiles: `.gemini/sandbox-macos-<profile>.sb`
- Set via: `SEATBELT_PROFILE=<profile>`

**Container-Based:**
- Docker or Podman containers
- Custom: `.gemini/sandbox.Dockerfile`, `.gemini/sandbox.bashrc`
- Build with: `npm run build:all`

**Proxied Networking:**
- Custom proxy for traffic control
- Set via: `GEMINI_SANDBOX_PROXY_COMMAND=<command>`

### Extensions

Located in:
- `<workspace>/.gemini/extensions/`
- `<home>/.gemini/extensions/`

**Extension Structure:**
```
.gemini/extensions/my-extension/
├── gemini-extension.json
└── GEMINI.md (optional)
```

**`gemini-extension.json`:**
```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "mcpServers": {
    "server-name": { "command": "node server.js" }
  },
  "contextFileName": "GEMINI.md",
  "excludeTools": ["run_shell_command"]
}
```

### Telemetry

Built on **OpenTelemetry (OTEL)** standard:

**Configuration:**
```json
{
  "telemetry": {
    "enabled": true,
    "target": "local|gcp",
    "otlpEndpoint": "http://localhost:4317",
    "logPrompts": true
  }
}
```

**CLI Flags:**
- `--telemetry` / `--no-telemetry`
- `--telemetry-target <local|gcp>`
- `--telemetry-otlp-endpoint <URL>`
- `--telemetry-log-prompts`

---

## Common Tasks

### Adding a New Tool

1. Create `packages/core/src/tools/my-tool.ts`
2. Implement tool interface with schema definition
3. Add tests in `my-tool.test.ts`
4. Register in `tool-registry.ts`
5. Update documentation in `docs/tools/`

### Modifying UI Components

1. Navigate to `packages/cli/src/ui/components/`
2. Components use Ink (React for CLIs)
3. Use `<Box>`, `<Text>`, etc. from Ink
4. Test with `ink-testing-library`
5. Follow React guidelines (no classes, Hooks only)

### Working with Configuration

1. Update type definitions in `packages/core/src/config/`
2. Add validation logic
3. Update schema if using JSON Schema
4. Document in `docs/cli/configuration.md`
5. Add tests for new config options

### Updating Documentation

Documentation in `/docs/`:
- `architecture.md` - System design
- `cli/` - CLI-specific docs
- `core/` - Core package docs
- `tools/` - Tool documentation
- `troubleshooting.md` - Common issues

**Always update docs when:**
- Adding new commands
- Changing behavior
- Adding configuration options
- Creating new tools

---

## Git Workflow

**Main Branch:** `main`

**Commit Messages:**
Follow [Conventional Commits](https://www.conventionalcommits.org/):
- `feat(cli): Add --json flag to config get`
- `fix(core): Handle null API responses`
- `chore(deps): Bump yargs from 17 to 18`
- `docs: Update authentication guide`

**Pull Request Guidelines:**
1. Link to existing issue (required)
2. Keep PRs small and focused (one feature/fix)
3. Use Draft PRs for early feedback
4. Ensure `npm run preflight` passes
5. Update relevant documentation
6. Write clear commit messages and PR descriptions

**Pre-commit Hook (Recommended):**
```bash
echo "
if ! npm run preflight; then
  echo 'npm preflight failed. Commit aborted.'
  exit 1
fi
" > .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit
```

---

## Known Issues and TODOs

### Outstanding Work Items

1. **Prompts Refactoring** (`packages/core/src/core/prompts.ts`)
   - Step 3: Refactor remaining files
   - Step 4: Update tests to reflect API changes

2. **Test Fixes**
   - `useGitBranchName.test.ts` - 2 skipped tests
   - `useToolScheduler.test.ts` - Mock setup difficulties

3. **Error Handling**
   - `clearcut-logger.ts` - Return specific errors for debugging

4. **Configurability**
   - `read-many-files.ts` - Make exclusion patterns configurable
   - Share exclusion list with glob tool

5. **SDK Issues**
   - `mcp-client.ts` - Remove hack once GenAI SDK supports callTool with request options

6. **UI Improvements**
   - `MaxSizedBox.tsx` - Consider alternative fallback when no room to render
   - `useThemeCommand.ts` - Refactor theme access to avoid forced renders

7. **Missing Implementations**
   - `server.test.ts` - Add mock response for code assist server test

### Recent Commits (Jan 2025)

- System-wide settings for administrators
- Improved 429 error handling for quotas
- Email-based Clearcut logging
- Turn ID tracking for tools and API responses
- Full terminal width for help output
- Various dependency updates and bug fixes

---

## Debugging

### VS Code

**Interactive Debugging:**
- Press `F5` to start debugging
- Or use "Attach" configuration after `npm run debug`

**Attach to Running Process:**
```bash
npm run debug  # Starts with --inspect-brk
# Then attach VS Code debugger
```

**Sandbox Debugging:**
```bash
DEBUG=1 gemini  # Enables sandbox debugging
```

### React DevTools

For debugging Ink UI components:

```bash
# Start CLI in dev mode
DEV=true npm start

# In another terminal, start React DevTools 4.x
npx react-devtools@4.28.5
```

The CLI should automatically connect.

### Common Debug Scenarios

**Tool Execution Issues:**
- Check sandbox configuration
- Verify tool is not in `excludeTools`
- Check file permissions
- Review tool approval settings (`autoAccept`)

**API Issues:**
- Verify API key in environment
- Check quota limits with `/stats`
- Review telemetry logs if enabled
- Check network connectivity

**Configuration Problems:**
- Run `gemini` with `--verbose` (if available)
- Check settings file syntax (JSON validation)
- Verify environment variable expansion
- Check precedence order (CLI > env > system > project > user)

---

## Security Considerations

### Tool Execution Safety

**Built-in Protections:**
- User confirmation required for modifying operations
- Sandbox isolation for untrusted code execution
- Tool whitelisting via `coreTools`
- Command blacklisting via `excludeTools`

**Important Notes:**
- `excludeTools` command restrictions use simple string matching (not secure against determined bypass)
- Use `coreTools` whitelist for explicit allowed commands
- Always enable sandboxing when running untrusted prompts
- Review tool approval before accepting

### Secrets Management

**Never commit:**
- API keys
- `.env` files with credentials
- `credentials.json`
- OAuth tokens

**Use environment variables:**
```bash
export GEMINI_API_KEY="your-key-here"
```

Or `.env` file (git-ignored):
```
GEMINI_API_KEY=your-key-here
GOOGLE_GENAI_USE_VERTEXAI=false
```

---

## Performance Considerations

### Token Usage Optimization

- Use `/compress` to summarize long conversations
- Leverage context caching (API key users only, not OAuth)
- Use `@` commands selectively for relevant files only
- Enable `fileFiltering.respectGitIgnore` to exclude build artifacts

### Large Codebase Handling

- Use `glob` and `grep` tools for targeted searches
- Avoid loading entire directory trees with `@src/` on large projects
- Consider breaking analysis into smaller chunks
- Use `read_many_files` with specific patterns

### Build Performance

- `npm run build` - Fast build (no sandbox)
- `npm run build:all` - Full build including sandbox (slower, 20-30s first time)
- Use `npm run build:packages` for package-only builds

---

## Resources

### Documentation
- [Main Docs](./docs/index.md)
- [Architecture](./docs/architecture.md)
- [CLI Commands](./docs/cli/commands.md)
- [Configuration](./docs/cli/configuration.md)
- [Tools API](./docs/core/tools-api.md)
- [Contributing](./CONTRIBUTING.md)
- [Troubleshooting](./docs/troubleshooting.md)

### External Links
- [Gemini API](https://ai.google.dev/gemini-api/docs)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OpenTelemetry](https://opentelemetry.io/)
- [Ink (React for CLIs)](https://github.com/vadimdemedes/ink)

### Community
- [GitHub Issues](https://github.com/google-gemini/gemini-cli/issues)
- [GitHub Discussions](https://github.com/google-gemini/gemini-cli/discussions)
- [File a Bug](https://github.com/google-gemini/gemini-cli/issues/new?template=bug_report.yml)

---

## Quick Reference

### Most Common Commands

```bash
# Development
npm run preflight           # Run all checks before commit
npm start                   # Run CLI from source
npm test                    # Run tests

# In CLI
/help                       # Show help
/stats                      # Show token usage
/tools                      # List available tools
/mcp                        # Show MCP servers
@path/to/file Ask about this file
!ls -la                     # Run shell command
/quit                       # Exit
```

### File Locations

- User settings: `~/.gemini/settings.json`
- Project settings: `.gemini/settings.json`
- Context files: `GEMINI.md` (configurable)
- Extensions: `.gemini/extensions/`
- Sandbox configs: `.gemini/sandbox.*`

### Key Environment Variables

```bash
GEMINI_API_KEY              # Gemini API key
GOOGLE_API_KEY              # Vertex AI API key
GOOGLE_GENAI_USE_VERTEXAI   # Use Vertex (true/false)
GEMINI_SANDBOX              # Sandbox mode
GOOGLE_CLOUD_PROJECT        # GCP project ID
```

---

## Changelog Highlights (v0.1.10)

**Recent Improvements:**
- System-wide settings configuration (#3498)
- Enhanced quota and 429 error handling (#3609, #3662, #3609)
- Full terminal width help output (#3515)
- Turn ID tracking for observability (#3039)
- Email-based Clearcut logging (#3620)
- MCP server filtering improvements (#3600)
- Various dependency updates and security patches

**Bug Fixes:**
- Invalid Docker command in examples (#3672)
- Grep test patches (#3747)
- NPX regression fix (#3610)
- Coverage reporting for CI (#3613)

See git log for complete history.

---

**This document is maintained for AI assistant context. Last updated: 2025-11-16**
