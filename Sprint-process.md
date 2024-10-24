# A flowchart for the weekly process looks as follows

```mermaid
graph TD 
A(Sprint Planning) --> B(A new sprint begins) 
B --> C(Daily Standups) 
C --> D(Development Work) 
D --> |-- Developers --| F(Sprint Review) 
D --> |--  Product Owners  --| E(Backlog Refinement for next sprint) 
E --> F 
F --> G(Sprint Retrospective)
G --> H(🎉🎉 Weekend 🎉🎉) 
H --> A 

subgraph Mondays
A
B
end
 
subgraph " "
D 
C 
end 


subgraph Thursdays
E
end
subgraph Fridays
F 
G 
end


style Mondays fill:#5c5c5c,stroke:#333,stroke-width:4px
style Thursdays fill:#5c5c5c,stroke:#333,stroke-width:4px
style Fridays fill:#5c5c5c,stroke:#333,stroke-width:4px
```

## Flowchart Summary:
> [!NOTE]
> - Sprint planning and new sprints on mondays
> - Daily standups (max 15 min) at 09 and development work after
> - Product owners refine the backlogs on thursdays to plan for the new sprint
> - Sprint review (max 1 h) & sprint retrospective (max 1 h) on fridays before the weekend.