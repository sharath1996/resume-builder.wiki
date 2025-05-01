**_What should UI contain?_**

For now, we need to two pages:

- Profile creation and modification
- Resume Generator for Job description

**Features of Profile creation page** 

- Ability to **C**reate, **R**ead, **U**pdate and **D**elete profiles from database.
- This page should be able to display and return the profile which is read from database as json.

**Features of resume generator page**

**Job Description**

- A `text-box` to enter the job description
- A  `Button` to hit enter!

**Resume Preview**

- A Preview of the resume (extracted and generated contents)
- Users should be able to modify the sections
- Button to export the resume as pdf

## Architecture

```mermaid
graph TD;
    A[User] -->|Enters details| B[Profile Creation Page];
    B -->|Stores data| C[Profile Database (MongoDB)];
    B -->|Retrieves data| C;

    A -->|Enters job description| D[Resume Generator Page];
    D -->|Processes input| E[AI Resume Generator];
    E -->|Fetches profile| C;
    E -->|Selects relevant details| F[Resume Components];
    
    F -->|Displays preview| G[Resume Preview];
    G -->|Allows user modifications| H[Editable Sections];
    G -->|Exports to PDF| I[PDF Exporter (LaTeX)];
    
    style A fill:#f4d03f,stroke:#000,stroke-width:2px;
    style B fill:#76D7C4,stroke:#000,stroke-width:2px;
    style D fill:#76D7C4,stroke:#000,stroke-width:2px;
    style E fill:#F5B041,stroke:#000,stroke-width:2px;
    style C fill:#BB8FCE,stroke:#000,stroke-width:2px;
    style F fill:#F7DC6F,stroke:#000,stroke-width:2px;
    style G fill:#F7DC6F,stroke:#000,stroke-width:2px;
    style H fill:#58D68D,stroke:#000,stroke-width:2px;
    style I fill:#EC7063,stroke:#000,stroke-width:2px;
```