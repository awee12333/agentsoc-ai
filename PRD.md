# AgentSOC — Product Requirements Document

## Overview
**Product:** AgentSOC
**Tagline:** Security operations center for detecting and containing autonomous agent incidents
**Domain:** Agent Security / SOC
**Target Users:** Web3 developers, DeFi operators, crypto-native organizations, AI agent builders

## Problem Statement
Agent Security / SOC teams face manual overhead, fragmented tooling, and lack of autonomous coordination for security operations center for detecting and containing autonomous agent incidents.

## Solution
AgentSOC deploys 7 specialized AI agents that work in concert to automate incident feed operations, provide real-time intelligence, and coordinate across recovery queue workflows.. Each agent handles a distinct responsibility, enabling continuous autonomous operation without human intervention.

## Agent Topology
- **Agent 1 — Threat Detector:** Handles threat detector responsibilities
- **Agent 2 — Incident Responder:** Handles incident responder responsibilities
- **Agent 3 — Kill Switch Agent:** Handles kill switch agent responsibilities
- **Agent 4 — Forensics Analyst:** Handles forensics analyst responsibilities
- **Agent 5 — Containment Agent:** Handles containment agent responsibilities
- **Agent 6 — Recovery Coordinator:** Handles recovery coordinator responsibilities
- **Agent 7 — Audit Logger:** Handles audit logger responsibilities

## Core Features
- Incident Feed view with real-time data and agent-driven insights
- Threat Map view with real-time data and agent-driven insights
- Kill Switch Panel view with real-time data and agent-driven insights
- Forensics Board view with real-time data and agent-driven insights
- Recovery Queue view with real-time data and agent-driven insights

## Technical Architecture
- **Runtime:** Multi-agent orchestration with event-driven coordination
- **Chain Support:** EVM-compatible chains + Solana
- **Data Layer:** Real-time on-chain indexing + off-chain enrichment
- **Auth:** Agent wallet with delegated permissions
- **Token Accounting:** ~18M tokens/day across all agents
- **Model:** mimo-v2.5 (routine) / mimo-v2.5pro (critical decisions)

## UI Requirements
- Single-page application with sidebar navigation
- 5 main views: Incident Feed, Threat Map, Kill Switch Panel, Forensics Board, Recovery Queue
- Dark theme with #DC2626 primary accent
- Real-time data updates with agent status indicators
- Responsive layout, accessibility compliant

## Success Metrics
- Agent uptime > 99.5%
- Task completion rate > 95%
- User time-to-insight < 30 seconds
- Cost per operation < $0.01

## MiMo Grant Alignment
- Demonstrates practical mimo-v2.5 / mimo-v2.5pro usage
- Multi-agent coordination with clear token accounting
- Real-world Web3 use case with measurable impact
- Open source, deployable, and extensible
