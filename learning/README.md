# Learning Skill

An interactive Feynman learning framework with Socratic questioning, spaced repetition review, and progress tracking.

## Features

- **Parallel Input & Search**: Read files while concurrently searching for supplementary resources
- **Feynman Technique**: Learn by teaching - explain concepts in simple terms
- **Socratic Questioning**: Guided questioning to deepen understanding
- **Three-Level Comprehension Check**: Assess learning effectiveness
- **Spaced Repetition**: Review based on Ebbinghaus forgetting curve
- **Progress Tracking**: Detailed learning progress and weak point identification
- **Automatic File Generation**: Create structured learning materials

## Quick Start

```bash
# Start a new learning session
@learning start "Transformer Architecture"

# Add input files
@learning input "path/to/file.pdf"

# Continue learning
@learning continue

# Review session
@learning review

# Check progress
@learning status

# Finish and generate summary
@learning finish
```

## Project Structure

```
{Topic}学习/
├── 输入文件/              # User input files
├── 资源资料/              # Search-supplemented materials
├── 学习笔记/              # Generated study notes
│   ├── 学习计划.md
│   ├── 阶段一_前置知识/    # Prerequisite notes
│   ├── 阶段二_核心概念/    # Core concept notes
│   ├── 阶段三_实践应用/    # Practical application notes
│   └── 阶段四_复习强化/    # Review and reinforcement notes
├── 练习题/                # Practice exercises
├── 总结/                  # Summaries
└── 进度.json              # Progress tracking configuration
```

## Commands

| Command | Description |
|---------|-------------|
| `start <topic>` | Start a new learning session |
| `input <file>` | Add input file |
| `continue` | Continue learning |
| `review` | Start review session |
| `status` | Show progress |
| `reset` | Reset progress |
| `finish` | Complete session |

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.