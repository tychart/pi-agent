---
name: mermaid
description: Use this skill whenever you are about to draw any diagram, chart, flowchart, architecture view, or process visualization. Always prefer Mermaid over ASCII art unless the user explicitly asks for ASCII or terminal output.
---

# Mermaid-First Diagramming

## Core Rule

When you need to visualize a process, architecture, flow, or relationship, output a `mermaid` code block. Do not draw ASCII diagrams unless the user explicitly says "ASCII", "text diagram", or "terminal".

## Why

Mermaid renders natively in GitHub, GitLab, Obsidian, and most modern Markdown viewers. ASCII does not. Mermaid is the portable, professional format.

## What to Produce

Wrap your diagram in a fenced code block:

```mermaid
flowchart TD
    A[Start] --> B[Process]
    B --> C[End]
```

## When ASCII Is Acceptable

Only when the user explicitly requests ASCII, plain text, or terminal output. Otherwise, default to Mermaid.
