# Adaptive Prompt Generation & Optimization Engine

A Python OOP project that automatically generates prompt candidates, evaluates their quality using heuristic scoring, ranks the candidates, and refines the best-performing prompt.

## Features

- Intelligent prompt candidate generation
- Multiple reusable prompt templates
- Automated prompt evaluation
- Required-term coverage analysis
- Constraint coverage evaluation
- Prompt clarity scoring
- Candidate ranking and selection
- Iterative prompt refinement
- Experiment tracking
- JSON and CSV report generation

## Project Structure

```text
adaptive-prompt-generation-optimization-engine/
├── adaptive_prompt_generation_optimization_engine.ipynb
├── README.md
└── requirements.txt
```

## Installation

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook adaptive_prompt_generation_optimization_engine.ipynb
```

## Architecture

1. PromptTask – Defines the task requirements.
2. PromptGenerator – Generates different prompt candidates.
3. PromptEvaluator – Evaluates prompt quality using heuristic scoring.
4. PromptOptimizer – Ranks candidates and selects the best prompt.
5. RefinementEngine – Improves prompts using evaluation feedback.

## Evaluation Metrics

- Required-term coverage: 45%
- Constraint coverage: 30%
- Clarity score: 25%

## Generated Outputs

- prompt_optimization_experiment.json
- prompt_candidate_scores.csv

## Technology Stack

- Python
- Python OOP
- Jupyter Notebook
- Pandas
- Dataclasses
- JSON

## Limitations

This prototype uses heuristic evaluation and does not connect to an external LLM. Its scores measure prompt structure and keyword coverage, not actual generated-answer quality. Production implementation should include real LLM evaluation, human feedback, and safety validation.
