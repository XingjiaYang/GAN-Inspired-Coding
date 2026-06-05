# Adversarial AI Coding Workflow

A GAN-inspired workflow for AI-assisted software development.

This project explores a practical multi-model coding loop where one AI model acts as the code generator, while other AI models act as independent reviewers. The human developer remains the final maintainer, deciding which review comments are valid and which changes should be applied.

## Core idea

The workflow is inspired by the generator-discriminator structure of GANs, but it is not a machine learning GAN in the strict mathematical sense.

Instead of training neural networks, this workflow uses role separation:

* **Generator**: produces and modifies code
* **Reviewers / Discriminators**: inspect the generated code for bugs, regressions, edge cases, packaging issues, and documentation mismatches
* **Human maintainer**: validates reviewer feedback, controls the direction of the project, and makes the final merge decision

The goal is not to let AI replace the developer.
The goal is to use multiple AI models with different strengths to reduce blind spots in software maintenance.

## Why only one generator?

Only one model is allowed to directly modify the codebase.

This keeps the code style, architecture, dependency choices, and error-handling patterns consistent. Multiple reviewers can provide diverse feedback, but only one generator applies changes.

In short:

```text
One writer. Multiple reviewers. One human maintainer.
```

## Example workflow

```text
1. The generator modifies the code.
2. The project is tested locally.
3. Independent reviewers inspect the diff.
4. Reviewer feedback is classified as blocking, important, or opinion-based.
5. The generator fixes only accepted issues.
6. The human maintainer performs the final review and merge.
```

## Roles

### Generator

The generator is responsible for implementation.

Typical tasks:

* Fix bugs
* Refactor targeted code
* Update packaging logic
* Improve CLI behavior
* Resolve dependency issues
* Produce reproducible builds

### Reviewers / Discriminators

Reviewers are not allowed to directly modify the codebase.

Their job is to identify:

* Correctness bugs
* Regressions
* Edge cases
* Cross-platform issues
* Packaging failures
* Dependency conflicts
* Documentation mismatches
* Overly broad or risky changes

### Human maintainer

The human maintainer decides:

* Which reviewer comments are valid
* Which issues are worth fixing
* Whether the generator's patch is acceptable
* Whether the final result is ready to merge or release

## Design principle

This workflow treats AI models as specialized tools rather than autonomous developers.

The generator is optimized for implementation.
The reviewers are optimized for criticism.
The human maintainer is responsible for judgment.

## Disclaimer

This project is GAN-inspired only at the workflow level. It does not train a GAN, does not implement adversarial neural network training, and does not claim mathematical equivalence to generative adversarial networks.

