# Research Engineering Assessment

## Dynamic Attribution in Collaborative Creative Systems

**Starter files:** [Download the complete assessment ZIP](hkgai-research-assessment.zip), then unzip it and open its project directory.

Suggested effort: 4–6 hours. Python 3.11+. No paid APIs, blockchain deployment or private data required. AI tools are allowed; disclose their use and be ready to explain your work. This is a synthetic recruitment exercise, not production work.

Implement `src/assessment.py` using the interface supplied. Treat versions as immutable nodes in a directed acyclic graph. Events specify parents, actor, and operations on named content units. Merge conflicts must be resolved explicitly by operations in the merge event; reject unresolved conflicting values. Reject cycles, missing parents, duplicate IDs and invalid operations. Retain historical versions.

1. Reconstruct each version, including branches, merges, deletion and replacement. Report provenance for surviving units.
2. Implement a transparent contribution estimator. Start with surviving-unit attribution or another documented baseline. Distinguish provenance from causal attribution; explain dependencies, interactions and what evidence would be needed for counterfactual claims. Do not assume scores are legal ownership.
3. Demonstrate how contributions change after a new participant joins, a branch merges, an operation is deleted or replaced. Include at least one negative or uncertain contribution scenario in your discussion.
4. Propose an experiment comparing your estimator with a baseline, including synthetic ground truth or human evaluation, limitations and complexity. Optional: implement a dependency-aware marginal contribution estimator or local tamper-evident hash chain.

## Interface

`reconstruct(events, version_id)` returns a dictionary mapping surviving unit IDs to dictionaries containing `value` and `actor`. `attribute(events, version_id)` returns a dictionary mapping actor IDs to numeric scores. Document score units and normalization. The supplied fixture uses unit-weight content, not real artistic quality.

## Submission

Create a separate repository (private with reviewer access is acceptable). Provide repository URL, exact commit SHA, matching ZIP archive, README with setup and execution commands, automated tests, method/limitations report (1–2 pages), AI-use disclosure and approximate effort. Do not include secrets, dependencies, real customer data or other candidates' work. Do not submit answers via public pull requests to this question repository. No application is sent by this repository.

## Run

```sh
python -m pip install -r requirements.txt
python -m pytest -q
```

The starter intentionally raises NotImplementedError. Public tests are illustrative, not exhaustive. Reviewers will use equivalent additional cases and a live explanation. No NFT marketplace, UI or paid service is required.
