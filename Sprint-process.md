# A flowchart for the weekly process looks as follows

```mermaid
graph TD 
A(Sprint Planning) --> B(A new sprint begins) 
B --> C(Daily Standups) 
C --> D(Development Work) 
D --> |Developers| F(Sprint Review) 
D --> |Product Owners| E(Backlog Refinement for next sprint) 
E --> F 
F --> G(Sprint Retrospective) 
G --> A 

subgraph Monday
A
B
end
 
subgraph Sprint Activities
D 
C 
end 

subgraph Scrum Events 
A
subgraph Thursday
E
end
subgraph Friday
F 
G 
end
end

style Monday fill:#5c5c5c,stroke:#333,stroke-width:4px
style Thursday fill:#5c5c5c,stroke:#333,stroke-width:4px
style Friday fill:#5c5c5c,stroke:#333,stroke-width:4px
```