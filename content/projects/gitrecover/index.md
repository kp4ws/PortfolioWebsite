---
title: "GitRecover"
subtitle: "Local AI Desktop App (CSCI 490 Capstone)"
core_tags: ["Python", "PySide6", "llama.cpp"]
weight: 2
github: "https://github.com/kp4ws/GitRecover"
tags: ["Python", "PySide6", "Qt-Material", "llama-cpp-python", "Qwen3-4B", "Git", "Local LLM", "Desktop App"]
features:
  - "Offline local inference: runs Qwen3-4B locally via llama-cpp-python so repository data never leaves the machine"
  - "Git disaster diagnosis: parses reflog history and dangling commit context to infer broken states and recommend recovery steps"
  - "Desktop GUI workflow: PySide6 and Qt-Material interface presenting diagnostics and guided recovery actions"
  - "Tested reliability: validated across nine simulated Git failure scenarios using structured system prompt rules and in-memory data schemas"
tech_stack:
  Frontend: "PySide6 (Qt), Qt-Material"
  Backend: "Python (Git reflog and dangling commit parsing)"
  AI / Inference: "llama-cpp-python (Qwen3-4B, local inference)"
  Architecture: "In-memory schema layer connecting UI, Git context, and LLM provider"
---
A local-LLM-assisted desktop application built for my CSCI 490 directed studies capstone to diagnose Git repository errors and suggest step-by-step recovery commands. Running Qwen3-4B fully offline keeps diagnostics private and removes any reliance on external APIs.
