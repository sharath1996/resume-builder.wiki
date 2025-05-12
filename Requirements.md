# This page is meant to capture the requirements

## Stake Holder level requirement(s)

#### Profile Handling

- The user shall be able to create, view, modify and delete the profile.
- The user shall have a dedicated window for his profile updates.
- The user shall be able to review his profile using Generative AI services.

#### Resume Generation

- The user shall be able to generate the resume based on given job description.
- The user shall be able to modify the generated resume before exporting.
- The user shall be able to choose the resume template before exporting.

#### Generative AI Resume Services (GAIReS)

- GAIReS shall have a service to review the profile based on the resume guidelines.
- GAIReS shall have a service to generate the resume contents based on the given job description.
- GAIReS shall have a service to take the feedback from the user if any on the generated contents.

#### Billing system

- Users shall be billed on usage basis of GAIReS Services.
- There shall be a model developed for billing of the GAIReS services.

## System Level Requirements

#### UI

- There shall be a dedicated page for the profile view, creation, modification and deletion.
- There shall be a dedicated page for users to enter the job description or fetch from the users.
- There shall be a dedicated page for users to handle the payments redirected from profile.

#### Database

- Database shall be available for user profiles and all the information shall be stored.
- This database shall be able to create, update, read and delete the user profiles and job applications.

#### AI Services

- There shall be an AI Service which can review the profile based on standard resume guidelines and provide the feedback.
- There shall be an AI Service which can review the job description and generate a json resume
- There shall be an AI Service which can self-correct and accept feedback from the users.

#### Resume Exporters

- There shall be a mechanism to choose the resume templates.
- There shall be a mechanism to export the give resume contents to selected PDFs.

#### Payment and Billing

## Component

#### UI - Profile

- Users shall be authenticated before performing any kind of profile operations.
- Users shall be able to create a new profile.
- Users shall be able to view an existing profile.
- Users shall be able to update an existing profile.
- Users shall be able to delete an existing profile.

#### UI - Resume Creator

#### DB - Profile and Job Apps

#### AI Service - Profile Reviewer

#### AI Service - Resume Generator

#### Resume Exporter - Templates

#### Resume Exporter - Rendering and Editing

#### Payment and Billing

