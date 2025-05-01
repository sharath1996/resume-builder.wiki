## Resume Builder V0

### What is Resume builder?

Resume builder is a generative AI application which can build resumes tailored to job descriptions based on the candidate profile.

### Architecture

The software architecture of the resume builder consists of multiple components:

- **UI** 
- **Rest APIs**
- **Database components**
- **Resume Builder**

 ```mermaid
architecture-beta
    group api(cloud)[Rest API]

    service profileDB(database)[Database] in api
    service resumebuilder(gravity-ui:circle-letter-k)[Resume Builder] in api
    

    
```