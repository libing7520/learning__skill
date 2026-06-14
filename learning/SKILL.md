---
name: "learning"
description: "Interactive Feynman learning framework with Socratic questioning, spaced repetition review, and progress tracking."
author: "Learning Skill Team"
version: "1.0.0"
license: "MIT"
tags: ["learning", "education", "feynman", "python", "transformer"]
homepage: "https://github.com/learning-skill/learning"
---

# Learning Skill

A comprehensive interactive learning framework based on the Feynman Technique and Socratic questioning method.

## Features

- **Parallel Input & Search**: Read files while concurrently searching for supplementary resources
- **Feynman Technique**: Learn by teaching - explain concepts in simple terms
- **Socratic Questioning**: Guided questioning after learning to check understanding
- **Three-Level Comprehension Check**: Assess learning effectiveness
- **Spaced Repetition**: Review based on Ebbinghaus forgetting curve
- **Progress Tracking**: Detailed learning progress and weak point identification
- **Automatic File Generation**: Create structured learning materials and exercises

## Quick Start

```bash
# Start a new learning session
@learning start "Python编程"

# Add input files
@learning input "notes.txt"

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
├── 练习题/                # Practice exercises (xx习题.md)
├── 总结/                  # Summaries (总结1.md, 总结2.md, ...)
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
| `finish` | Complete session and generate summary |

## Exercise Generation

When learning a concept, corresponding exercises are automatically generated:
- File naming: `练习题/{concept}习题.md`
- Each exercise file contains:
  - Multiple choice questions
  - Fill-in-the-blank questions
  - Code practice questions
  - Short answer questions
  - Solutions

## Progress Tracking

The `进度.json` file tracks:
- Current stage and concept
- Stage completion status
- Understanding scores per concept
- Weak points
- Learning duration
- Next review time
- Completion rate
- Learning history records

## License

MIT License

## Contributing

Contributions are welcome! Please submit issues and pull requests.