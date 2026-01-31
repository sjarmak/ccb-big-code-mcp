# Big Code MCP Benchmark

Benchmark tasks for evaluating AI coding agents on large codebases (1GB+) where Sourcegraph MCP tools provide significant value over local search.

Part of [CodeContextBench](https://github.com/sjarmak/CodeContextBench).

## Overview

| Attribute | Value |
|-----------|-------|
| **Tasks** | 4 |
| **Repositories** | Kubernetes (Go), VS Code (TypeScript), TensorRT-LLM (Python/C++), Servo (Rust) |
| **Difficulty** | Hard |
| **Task Type** | Feature implementation in large codebases |
| **Evaluation** | Test suite execution |
| **MCP Expected Value** | High |

## Why This Benchmark Exists

Standard coding benchmarks use small-to-medium repositories where local `grep` and `find` are sufficient for code navigation. Real enterprise development involves codebases with millions of lines of code across hundreds of packages, where understanding architectural patterns requires semantic search across the entire codebase.

This benchmark tests whether agents with access to Sourcegraph MCP tools (keyword search, natural language search, deep search) can implement cross-cutting features more effectively than agents limited to local file system tools.

## Tasks

| Task ID | Repository | Language | Description | Time Limit |
|---------|-----------|----------|-------------|------------|
| `big-code-k8s-001` | kubernetes/kubernetes | Go | Implement `NoScheduleNoTraffic` taint effect | 20 min |
| `big-code-vsc-001` | microsoft/vscode | TypeScript | Fix stale diagnostics after Git branch switch | 20 min |
| `big-code-trt-001` | NVIDIA/TensorRT-LLM | Python/C++ | Add `W4A8_MXFP4_INT8` quantization mode | 25 min |
| `big-code-servo-001` | servo/servo | Rust | Add `scrollend` DOM event support | 25 min |

### Why MCP Helps

Each task involves logic distributed across many packages. For example, the Kubernetes taint effect task requires changes in the scheduler, admission controllers, endpoint controller, and node controller. Local grep requires dozens of separate searches and risks missing critical locations. MCP tools can find all references semantically in a single query.

## Task Structure

```
big-code-k8s-001/
├── task.toml           # Harbor task metadata (repo, language, difficulty, MCP config)
├── instruction.md      # Detailed task description and success criteria
├── CLAUDE.md           # Architecture notes and search strategy guidance
├── repo_path           # Path to repository root in container
├── reward.json         # Reward structure for evaluation
├── environment/
│   └── Dockerfile      # Container with pre-cloned repository
├── tests/
│   └── test.sh         # Validation script
└── solution/
    └── solve.sh        # Reference solution wrapper
```

## Running Tasks

### With Harbor

```bash
# Baseline agent (local tools only)
harbor run \
  --path ccb-big-code-mcp/big-code-k8s-001 \
  --agent-import-path agents.claude_baseline_agent:BaselineClaudeCodeAgent \
  --model anthropic/claude-sonnet-4-20250514

# MCP-enabled agent (Sourcegraph semantic search)
source .env.local
export ANTHROPIC_API_KEY SOURCEGRAPH_ACCESS_TOKEN SOURCEGRAPH_URL

harbor run \
  --path ccb-big-code-mcp/big-code-k8s-001 \
  --agent-import-path agents.mcp_variants:StrategicDeepSearchAgent \
  --model anthropic/claude-sonnet-4-20250514
```

### MCP Configuration

Tasks automatically configure Sourcegraph MCP when `SOURCEGRAPH_ACCESS_TOKEN` and `SOURCEGRAPH_URL` environment variables are set. The setup script in `task.toml` creates the MCP configuration at `/root/.config/claude/mcp.json`.

## Evaluation

Tasks are evaluated by running the test suite in `tests/test.sh`. The test checks:

- Feature is correctly implemented
- Existing tests still pass
- Code follows repository conventions

## Design Decisions

- **One task per repository**: Each task targets a different large codebase to test generalization across languages and architectures.
- **Feature implementation over bug fixes**: New features require understanding architectural patterns, not just finding a specific bug location.
- **Hard difficulty only**: These are intentionally challenging tasks where MCP provides the clearest advantage.

## License

Task definitions are licensed under Apache-2.0. The target repositories have their own licenses.
