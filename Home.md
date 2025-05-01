# Resume Builder V0

## What is Resume builder?

Resume builder is a generative AI application which can build resumes tailored to job descriptions based on the candidate profile.


## What can Resume builder do?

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


## How to build? 

The software architecture of the resume builder consists of multiple components:

### User Interface

For users to interact with application, we need a front end UI. A easy to build UI tool is streamlit. (This can be swapped with more sophisticated UI tools in future, but for now let's keep it simple)

### Rest APIs

Since, we are thinking of switching the streamlit with something else, we need to create Rest APIs so that any UI frameworks can work on. 
As of today, we need Rest APIs for:

- CRUD operations of profile database
- Update the Job Description
- Generate the json resume
- Modify the json resume
- Generate pdf resume

### Profile database

Since we are thinking as product, we need to store the details in a scalable database.
All we need to do is use a good scalable database which can store information in json format. 
**MongoDB** is a easy choice for this and the database should contain the following per `user`

- Profile information (Single Dict)
- Job Application (List of dicts)
  - Job description
  - Generated Json resume

### Resume Builder (This is the core)

The intention of this project is to tailor your resume according to the job description; thus we need the following:

**Categorization of profile**

By looking at the resume, can we categorize the profile into one of the following:

- Graduates with no experience
- Graduates with previous experience
- Entry level candidates and junior roles 
- Experienced candidates
- Senior Management
- Executive management

To start with, we will support `Graduates with previous experience` and `Experienced candidates`

We can have a template defined for each of the category (highlighting what is needed at each level is the key).

**Generation of Json resume**

By looking at the job description, generative AI should perform the following:

- Generate a profile headline?
- Select the projects based on the profile category which are relevant to the job description.
- Select skills, tools and programming languages from the projects that are relevant to the job description. 
- Select papers, patents, talks and other achievements that are relevant to the job description.

Once this is generated, we can then ask for user to review and modify it as needed for his job!

### Resume Exporter

At last, we cannot apply to job with json resumes, so we then create a pdf resume based on `Latex` give it to user!

