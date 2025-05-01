# Database 

We will use mongoDB for our database and we will have a wrapper around that to perform the operations to database. 
This ensures that even if we change the database, we don't break the code. 

## Features of the database wrapper

### Profiles

- **Create** Create a new profile with profile name 
- **Read** Read the profile with profile name
- **Update** Update the profile name
- **Delete** Delete the profile name
- **Get All Profiles** Get all the available profile names

**Class Diagram**

```mermaid

classDiagram
classDiagram
classDiagram
class ProfileDatabase {
   + create(param_profileName, param_profile)
   + read(param_profileName)
   + update(param_profileName, param_profile)
   + delete(param_profileName)
}
```

In future, we can have authentication wrapper written around these operations.

#### What should go in database?

- Name of the profile (str)
- Full name of the candidate (str)
- Current Residence (str)
- Contact number (str) (as it involves country codes)
- LinkedIn profile hyperlink (str) 
- GitHub profile hyperlink (str)
- Custom profile hyperlink (str)
- About candidate (str)
- Work experience (list)
  - Company name (str)
  - Designation (list)
    - start date (datetime)
    - end time (datetime / str)
    - designation name (str)
    - place(str)
    - projects(list)
      - project (str) (markdown)
    - achievements
    - skills (list[str])
- Education(list)
  - Institution name (str)
  - Degree (str)
  - start date(datetime)
  - end date (datetime)
  - grade(str)
  - Place
  - projects(list)
    - project(str)
    - highlights(str)
- Certifications and license (list)
  - name (str)
  - issuing Authority (str)
  - issue date (str)
  - expiry date (str)
- Papers (list)
  - Paper title (str)
  - Abstract (str)
  - Publisher details (str)
  - Hyperlink (str)
  - Date of publication (datetime)
- Patent (list)
 - Patent title (str)
 - Abstract (str)
 - Patent Office (str)
 - Publishing date (datetime)
- Talks (list)
 - Talk title (str)
 - Abstract (str)
 - Place (str)
 - date(datetime)
- Skills (list[str))
- Job Applications (list)
  - job description(str)
  - generated resume (dict)