# Rules for work processes

## Our chosen work process
> [!WARNING] 
> Put info about sprints here
> Also put info about pair programming here

### Sprint process
#### A flowchart for the weekly sprint process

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

#### Flowchart Summary:
> [!NOTE]
> - Sprint planning and new sprints on mondays
> - Daily standups (max 15 min) at 09 and development work after
> - Product owners refine the backlogs on thursdays to plan for the new sprint
> - Sprint review (max 1 h) & sprint retrospective (max 1 h) on fridays before the weekend.

### Sprint Planning
#### **Meeting Template**

- **Time & Place:** Monday 09:00. Discord
- **Purpose:** The product owners present their vision for the current sprint. Developers can give feedback instantly on workload and prioritization.
- **Note taking:** Scrum master
- **Duration**: max 1 hour
- **Meeting Breakdown**:
    - **Backlog Review**: 15 minutes
    - **Define Sprint Goal**: 15 minutes
    - **Select Backlog Items & Estimation**: 30 minutes

### Backlog Refinement

> [!WARNING]
> Only for product owners

#### **Template**
- **Time & Place:** Thursdays after the daily standup 
- **Purpose:** Product owners discuss their vision for the product and will decide prioritization for the upcoming sprint.
- **Duration**: 3-4 hours
- **Breakdown**:
    - The product owners will review and prioritize user stories for the upcoming sprint. 


### Sprint Review
#### **Meeting Template**

- **Time & Place:** Friday after class. Remote workers needs to be available in discord when the review takes place.
- **Note taking:** Product owners takes notes
- **Purpose:** Receive feedback from developers and stakeholders. Discuss the product and vision and potential changes in priorities. Celebrate group accomplishments.
- **Duration**: 30-60 minutes
- **Meeting Breakdown**:
    - **Demo of Completed Work**: 20-50 minutes
    - **Wrap-Up:** 5-10 minutes

### Sprint Retrospective
#### Meeting Template

- **Time & Place:** Takes place after the sprint review
- **How:** Product owners create an anonymous google docs. Everybody gets to give their feedback based on the picture below.
- **Note taking:** Scrum master
- **Purpose:** To track improvement items and follow-ups for the next sprint. Capture what went well, what didn’t go well, and specific action items for improvement in the next sprint. See picture below
- **Duration:** 30-60 minutes
- **Meeting Breakdown:**
    - Create a google docs and receive feedback from team.
    

### Pair Programming

    Assessing Suitability of Pair Programming
    If both partners prefer working solo or face scheduling conflicts, they can agree that pair programming might not be the best method for them.

    Comfort: If solo work is more productive, discuss the best approach.
    Scheduling: If scheduling conflicts arise often, reassess the practicality of pairing.
    Agreement: Partners can adjust their style, opting for solo work with regular check-ins.

Why: Recognizing when pair programming isn't working helps maintain productivity and comfort.

    Define Roles: Driver and Navigator
    The Driver writes the code, focusing on implementation, while the Navigator reviews and gives feedback.

    Driver: Stays focused on coding.
    Navigator: Thinks ahead, providing feedback and suggestions.

Why: This prevents tunnel vision, balancing productivity and quality.

    Clear Communication
    Maintain continuous, open communication, explaining thoughts and ideas while remaining open to feedback.

    Active Listening: Listen carefully and respect input.
    Constructive Criticism: Offer respectful feedback without taking it personally.
    Questions: Ask questions to foster learning.

Why: Clear communication reduces mistakes and enhances shared learning.

    Switch Roles Regularly
    Switching roles helps both partners gain experience and prevents burnout.

    Comfort Zone: Switching challenges both partners to develop new skills.
    Flow State: Avoid switching roles during productive moments.

Why: Role switching balances skill development and maintains energy.

    Shared Goals and Understanding
    Ensure both partners agree on the task’s objectives before starting.

    Task Breakdown: Split the task into manageable steps.
    Techniques: Agree on coding techniques and tools.

Why: Clear understanding reduces confusion and rework.

    Focus on Quality Over Speed
    The goal is to write clean, maintainable code, not just to finish quickly.

    Code Review: Carefully review code together.
    Alternative Solutions: Discuss and compare different approaches.

Why: Prioritizing quality ensures robust, long-term code.

    Take Regular Breaks
    Short breaks help maintain energy and prevent burnout.

    Pomodoro Technique: Use time management methods to balance work and rest.
    Rest: Use breaks to clear your mind.

Why: Regular breaks keep mental sharpness and boost creativity.

    Reflection and Feedback
    After each session, reflect on what went well and areas for improvement.

    Celebrate Successes: Highlight good collaboration.
    Address Challenges: Discuss what could be improved.
    Plan for Improvement: Set small goals for the next session.

Why: Continuous feedback helps refine the process and strengthen teamwork.

    Handling Absence
    If one partner is absent, follow these guidelines to keep progress on track:

    Advance Notice: Communicate absences early to adjust schedules.
    Individual Tasks: Work on minor tasks solo, but save major decisions for both.
    Updates: Inform the absent partner of any progress.
    Flexibility: Discuss alternative ways to collaborate if absences are frequent.

Why: Managing absences ensures progress without leaving anyone behind.
### Working Methodology

The project will be carried out using Agile methodology, with each day starting with a daily standup. 
Project documentation will be done in English.
> [!WARNING]
> TBD - Missing a workflow chart

### Daily Standup
> [!NOTE]
> - Start at 9:00 AM
> - Duration: approximately 15 minutes    
> - The meeting should be brief, with team members discussing what they accomplished the previous day and any issues that have arisen.    


## Work rules
> [!WARNING] 
> Put info about working hours here

### Working Hours

Working hours are set at 40 hours per week. Work takes place on weekdays, with client meetings scheduled on Wednesdays and Fridays.

### Rules for remote work

Communication:
- Inform your team that you are working from home.
- Notify the team on Discord in advance.
- Find out what you need to do for the day.
- Contribute feedback, thoughts, and ideas.
- Let everyone share their views, and listen to them even if you disagree.

Availability:
- Be available during work hours through the communication tools used.
- Try to respond on Discord if someone tries to contact you.
- Reply to messages within a reasonable time.
- Inform the team if there are times when you won’t be available.
- Be active in group work and on Discord.
- Participate in daily standups and other scheduled meetings.
- If you are busy during regular work hours, make time to catch up on what you missed or didn’t finish that day, or at another time agreed upon with the team.

Responsibility and Follow-up:
- Take responsibility and follow up on your tasks. Report what you've done and ask questions if necessary.
- Try to complete your tasks on time.
- Be accountable, and make sure you know what your task is.
- Report what you’ve done during the daily standups.
- Notify the team if you encounter any issues.
- Let the team know if you need help with a task.
- Keep the team informed about the status of your activity.


## Our chosen work process
> [!WARNING] 
> Put info about remote work here