# Implementation Plan: AI Inference Parameters

**Status**: [ ] Not Started | [/] In Progress | [ ] Completed

This document tracks the implementation of `temperature`, `repeat_penalty`, and `top_p` parameters in the OpenWhispr UI and reasoning service.

## Goal
Add user-configurable parameters to control LLM behavior (determinism, creativity, and repetition) specifically for local/custom models like Gemma.

## Proposed Changes

### 1. State Management
- [x] **useSettings.ts**: Add `reasoningTemperature`, `reasoningRepeatPenalty`, and `reasoningTopP` to the `ReasoningSettings` interface.
- [x] **settingsStore.ts**: Add state properties and setters. Implement `readNumber` to persist these float values in `localStorage`.

### 2. Service Integration
- [x] **BaseReasoningService.ts**: Update `ReasoningConfig` interface to include `topP` and `repeatPenalty`.
- [x] **ReasoningService.ts**: Inject these settings into `processText` and pass them down to providers (`processWithLocal`, `processWithOpenAI`, etc.).

### 3. User Interface
- [x] **SettingsPage.tsx**: Add sliders for Temperature (0.00-1.00), Repeat Penalty (1.00-2.00), and Top P (0.00-1.00) in the AI Models section.
- [x] **AgentModeSettings.tsx**: Replicate controls for consistency in Agent Mode.
- [x] **translation.json**: Add English labels and help text for the new parameters.

## Progress Notes
- [2026-03-21]: Implementation started. Plan approved and saved to project docs.
