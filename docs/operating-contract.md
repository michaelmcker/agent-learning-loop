# Agent Learning Loop: operating contract

## Purpose

Detect recurring execution friction, review learning candidates, and safely improve agent systems.

## Required inputs

- A written objective and authorized scope.
- Named source material with provenance and collection date.
- An owner for decisions and an approver for external actions.
- A destination for artifacts and an explicit success condition.

## Stages

### 1. Observe friction

**Output:** a reviewable stage record containing source references, decisions, unresolved gaps, and the next permitted transition.

**Gate:** the workflow cannot advance when required evidence is absent, scope is ambiguous, or an external action lacks approval.

### 2. Cluster problems

**Output:** a reviewable stage record containing source references, decisions, unresolved gaps, and the next permitted transition.

**Gate:** the workflow cannot advance when required evidence is absent, scope is ambiguous, or an external action lacks approval.

### 3. Candidate learning

**Output:** a reviewable stage record containing source references, decisions, unresolved gaps, and the next permitted transition.

**Gate:** the workflow cannot advance when required evidence is absent, scope is ambiguous, or an external action lacks approval.

### 4. Human review

**Output:** a reviewable stage record containing source references, decisions, unresolved gaps, and the next permitted transition.

**Gate:** the workflow cannot advance when required evidence is absent, scope is ambiguous, or an external action lacks approval.

### 5. System update

**Output:** a reviewable stage record containing source references, decisions, unresolved gaps, and the next permitted transition.

**Gate:** the workflow cannot advance when required evidence is absent, scope is ambiguous, or an external action lacks approval.

## Failure policy

- Stop on scope, privacy, credential, or approval uncertainty.
- Preserve the last verified artifact and describe the failed transition.
- Do not convert unavailable observations into zero values.
- Resume only after the blocking condition has an attributable resolution.

## Completion evidence

Completion requires stage outputs, gate results, final artifact location, approver or release rule, and readback evidence appropriate to the system.
