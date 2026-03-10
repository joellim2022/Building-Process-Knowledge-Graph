# PROD: Process Routing Discovery from Relational Data

Discover **process routing behaviour directly from relational databases
--- without requiring event logs.**

This repository contains the code, datasets, and experiments for the
**PROD framework**, which reconstructs **process routing graphs from
relational databases** and identifies the **attributes that drive
routing decisions**.

Traditional process mining approaches assume that **event logs already
exist**. In many operational systems, however, behaviour is recorded
implicitly through **updates across relational tables**. PROD addresses
this gap by inferring routing behaviour directly from relational data.

------------------------------------------------------------------------

## Key Idea

Instead of starting from event logs, PROD operates **directly on
relational tables**.

It reconstructs how process instances move across tables and identifies
the factors that influence alternative outcomes.

Example routing paths:

customers → orders → payment → delivery\
customers → orders → failure → cancellation

Routing decisions may depend on attributes such as:

-   customer risk rating
-   customer location
-   wallet balance
-   product category

These attributes explain **why different records follow different
process paths**.

------------------------------------------------------------------------

## Framework Overview

The framework consists of four stages.

### 1. Candidate Successor Detection

Identify potential relationships between tables using statistical
linkage signals:

-   Jaccard similarity of value sets
-   Kolmogorov--Smirnov distribution tests
-   value overlap metrics

Temporal attributes are used to infer ordering relationships between
tables.

------------------------------------------------------------------------

### 2. Successor Discovery

For each row in a table, the framework identifies the **next table
visited by the same reconstructed process instance**.

This produces a **routing graph** where:

-   nodes = tables
-   edges = observed process transitions

------------------------------------------------------------------------

### 3. Routing Driver Learning

For tables with multiple possible successors, PROD learns routing rules
using:

-   Random Forest classifiers
-   TreeSHAP feature attribution

This reveals which attributes drive routing decisions.

------------------------------------------------------------------------

### 4. Semantic Interpretation

The identified routing drivers are converted into **human-readable
explanations** using a language model, enabling business users to
interpret routing behaviour.

------------------------------------------------------------------------

## Repository Structure

    .
    ├── Data Generation/        # scripts for generating synthetic relational datasets
    ├── Sample Data/            # example datasets used in experiments
    ├── experiments/            # notebooks implementing the framework
    │
    ├── ProfilePrimitives.ipynb
    ├── DiscoverLinks.ipynb
    ├── BuildSequences.ipynb
    ├── Combined.ipynb
    │
    ├── event_graph.html        # interactive routing graph visualisation

------------------------------------------------------------------------

## Example Dataset

The included synthetic dataset simulates an **order processing system**
with tables such as:

-   customers
-   orders
-   payments
-   deliveries
-   refunds
-   cancellations

These tables mimic how operational systems store process behaviour
**without explicit event logs**.

------------------------------------------------------------------------

## Running the Pipeline

### 1. Clone the repository

    git clone https://github.com/yourusername/Building-Process-Knowledge-Graph.git
    cd Building-Process-Knowledge-Graph

### 2. Install dependencies

    pip install pandas numpy scikit-learn shap networkx matplotlib

### 3. Run notebooks

Execute the notebooks in order:

    ProfilePrimitives.ipynb
    DiscoverLinks.ipynb
    BuildSequences.ipynb
    Combined.ipynb

The final output is a **process routing graph inferred from relational
tables**.

------------------------------------------------------------------------

## Research Context

Most process mining research assumes that event logs already exist.

However, many operational systems store behaviour only through **row
updates across relational tables**.\
PROD demonstrates that process routing behaviour, decision drivers, and
explanations can be inferred **directly from relational data**,
expanding the scope of process analysis beyond traditional
event-log-based settings.

------------------------------------------------------------------------

## Citation

If you use this repository in academic work, please cite:

Process Routing Discovery from Relational Data (PROD)

------------------------------------------------------------------------

## License

MIT License
