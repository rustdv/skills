# **RustDV Agent Skills**

Welcome to the **RustDV Agent Skills** repository. This project provides a collection of agent skills, prompts, and tool definitions designed to help AI agents generate, configure, and maintain digital verification testbenches using [rustdv](https://github.com/rustdv).

> **Note:** These skills are currently in a rudimentary, early-stage form. They provide foundational capabilities and are intended to be iteratively improved, expanded, and refined over time.

## **Overview**

Hardware verification in Rust using rustdv offers safety, performance, and modern language features. To accelerate testbench development, this repository provides specialized skills that autonomous or semi-autonomous AI agents can consume to:

* **Generate Testbenches:** Boilerplate setup and structure for new rustdv testbenches.  
* **Configure Verification Environments:** Define drivers, monitors, scoreboards, and coverage models.  
* **Assist in Debugging:** Provide structured guidance for agentic error correction and testbench refinement.

## **Current Status & Roadmap**

* \[x\] Initial seed skills for basic testbench generation.  
* \[ \] Refine agent instructions for complex hardware interface patterns.  
* \[ \] Add standardized evaluation benchmarks for agent-generated testbenches.  
* \[ \] Expand reusable verification component templates.

## **How to Use**

Depending on your agent framework (e.g., LangChain, AutoGen, Claude Desktop, Custom LLM Runners):

1. **Import Skills:** Load the skill prompts/tools into your agent's system context or tool registry.  
2. **Execute Workflows:** Prompt your agent to generate or modify a rustdv testbench by supplying the target design interface specifications.

## **Contributing**

Contributions are welcome\! Since these skills are evolving, feedback, improved prompt templates, and new feature definitions are greatly appreciated. Feel free to open an issue or submit a pull request.

## **License**

This project is dual-licensed under either:

* Apache License, Version 2.0 ([LICENSE-APACHE](http://docs.google.com/LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)  
* MIT license ([LICENSE-MIT](http://docs.google.com/LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.
