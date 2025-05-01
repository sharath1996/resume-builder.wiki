## Resume Builder V0

### What is Resume builder?

Resume builder is a generative AI application which can build resumes tailored to job descriptions based on the candidate profile.


### What can Resume builder do?

- Create a detailed user profile with following

  - Personal details such as name, place of residence, contact info, LinkedIn, GitHub and personal profiles.
  - Work experience with detailed project and contribution info
  - Education Details
  - Licenses and Certifications
  - Skills
  - Achievements - Patents, Publications, Awards, Talks
  - Interests

- From the profile details resume generator should be able to generate the following
  - Profile Category: Student, Entry level, mid-senior, senior management, executive
  - Tailored resume according to the given job description and profile category


### How to build? 

The software architecture of the resume builder consists of multiple components:

##### User Interface

For users to interact with application, we need a front end UI. A easy to build UI tool is streamlit. (This can be swapped with more sophisticated UI tools in future, but for now let's keep it simple)

**_What should UI contain?_**

For now, we need to two pages:

- Profile creation and modification
- Resume Generator for Job description

**Features of Profile creation page** 

- Ability to **C**reate, *R**ead, **U**pdate and **D**elete profiles from database.

**Features of resume generator page**

**Job Description**

- A `text-box` to enter the job description
- A  `Button` to hit enter!

**Resume Preview**

- A Preview of the resume (extracted and generated contents)
- Users should be able to modify the sections
- Button to export the resume as pdf
