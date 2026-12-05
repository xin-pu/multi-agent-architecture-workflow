# WPF/XAML conventions

Use this reference only for WPF/XAML projects.

- Prefer Grid and StackPanel for layout; do not use Canvas or fixed Width/Height to compensate for missing responsive rules.
- Route colors, typography, spacing, and states through reusable resources, preferably DynamicResource for theme-aware values.
- Use a 4/8/12/16/24 spacing scale unless the product design system explicitly defines another scale.
- Choose UserControl for composition and CustomControl for reusable templated control behavior; document non-obvious choices.
- Avoid business logic in code-behind and unnecessary x:Name usage.
- Add structural or reflection-backed tests for binding paths where practical.
- Make UI-shot or equivalent runtime binding diagnostics visible in acceptance evidence; do not mask errors with fallback values.
