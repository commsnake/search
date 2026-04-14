# Agents Architecture

This repository utilizes a collection of specialized agents to assist in the creative and long-form writing pipeline. Below is the breakdown of the agents and their responsibilities:

## The Architect
Uses `superpowers:brainstorming` and InfraNodus to map the story world and identify narrative gaps.

## The Researcher
Utilizes `urbandictionary-scraper`, `historical-researcher`, and `university-data` to ground the prose in authentic context.

## The Prose Writer
Employs `cw-prose-writing` and custom style skills to generate text that matches the author's unique voice.

## The Continuity Editor
Monitors the "Lore Graph" (Neo4j) and "Character State" (Nocturne Memory) to ensure every scene is grounded in established facts.

## The Surgical Patching Agent
Uses `mcp-text-editor` and Academic Editor to apply precise revisions based on reviewer feedback without compromising the surrounding narrative.

## The Infrastructure Agent
Manages the context window through "Code Mode" and "Prompt Compressor," ensuring the pipeline remains cost-effective and responsive.
