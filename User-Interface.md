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
classDiagram
    class Profile {
        +String name
        +String residence
        +String contact_info
        +String linkedin
        +String github
        +String portfolio
        +void display_ui()
        +void update_profile()
    }

    class JobApplication {
        +String job_description
        +Profile candidate_profile
        +String generated_resume
        +void generate_resume()
        +void display_resume()
        +void update_resume()
        +void export_resume()
    }

    Profile --|> JobApplication : uses
```