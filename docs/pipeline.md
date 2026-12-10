# Pipeline

## Från commit till merge

```mermaid
flowchart LR
  B[branch + commit] --> PR[pull request]
  PR --> Q[Kvalitet: lint · format · test]
  PR --> BU[Bygg]
  Q --> S{gröna?}
  BU --> S
  S -->|ja| M[merge]
  S -->|nej| F[fixa, pusha igen]
  F --> PR
```

## Tider

| Steg | Tid (kvalitet) | Tid (bygg) |
|---|---|
| npm ci | 5s | 6s |
| lint | 1s | - |
| format:check | 1s | - 
| test | 1s | - |
| build | - | 2s |
| Hela körningen | 23s |

## Ruleset

- Skyddar `main`: ändringar måste gå via en pull request.
- Checkarna `Kvalitet` och `Bygg` måste vara gröna före merge.
- <t.ex. antal godkännanden, eller om någon får kringgå reglerna>