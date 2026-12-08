# Task 3: Typography and Styling Architecture

A token is named `--color-primary` instead of `--blue` so its semantic role can evolve across themes without renaming variables across stylesheets. Styling with classes rather than IDs keeps specificity low and predictable so components remain reusable without override conflicts.
