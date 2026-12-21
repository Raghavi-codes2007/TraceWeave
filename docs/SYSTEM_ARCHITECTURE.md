# TraceWeave – System Architecture

## 1. Overview

TraceWeave follows a modular architecture that separates source-code processing, structural analysis, relationship detection and architecture visualization.

The design prioritizes Java as the initial supported language while allowing additional language analyzers, such as Python, to be integrated in the future.

## 2. High-Level Architecture

The system consists of the following major layers:

1. **Presentation Layer:** Provides the user interface for uploading code and exploring diagrams.
2. **Input Processing Layer:** Validates and prepares uploaded source-code files.
3. **Language Analysis Layer:** Parses source code using language-specific analyzers.
4. **Intermediate Representation Layer:** Stores extracted software components and relationships in a common structure.
5. **Architecture Generation Layer:** Converts analyzed information into architecture models.
6. **Visualization Layer:** Displays interactive architecture diagrams.

## 3. System Workflow

```text
        USER
          |
          v
   Upload Source Code
          |
          v
   Input Validation
          |
          v
   Language Detection
          |
          v
   Language-Specific Parser
       /          \
      v            v
  Java Parser   Python Parser
  (Initial)     (Future)
       \          /
        v        v
   Code Structure Analysis
          |
          v
   Intermediate Representation
          |
          v
   Relationship Detection
          |
          v
   Architecture Generation
          |
          v
   Interactive Visualization
          |
          v
   User Explores Architecture
```

## 4. Core Modules

### 4.1 Input Processing Module
- Accepts source-code files and supported project inputs.
- Validates file types and input structure.
- Identifies the programming language.

### 4.2 Language Analysis Module
- Parses source code.
- Extracts classes, interfaces, methods and attributes.
- Identifies language-specific constructs.
- Initially implements Java analysis.

### 4.3 Intermediate Representation Module

Creates a common internal representation of extracted information.

It stores:
- Component names.
- Component types.
- Attributes and methods
