# github-actions-lab

## Learning Outcomes

1. **Workflow, job, and step**  
   A workflow is an automated process defined in a YAML file. A workflow contains one or more jobs, and each job contains steps. Steps are individual commands or actions that run in order within a job.

2. **Creating a GitHub Actions workflow**  
   I created `lab-actions.yml` in the `.github/workflows/` directory. The workflow is triggered whenever code is pushed to the repository.

3. **Parallel jobs and sequential steps**  
   In the initial workflow, `job-one` and `job-two` had no dependency, so GitHub Actions could run them in parallel. Inside `job-one`, Step 1 ran before Step 2 because steps run sequentially within a job.

4. **Adding a job dependency**  
   I added `needs: job-one` to `job-two`. This made `job-two` wait until `job-one` completed. The successful workflow run shows the order `job-one → job-two`.

## Screenshot the output

### 1. Initial Workflow Run

The initial workflow ran successfully. Both jobs completed independently, demonstrating that jobs run in parallel by default.

<p align="center">
  <<img width="513" height="473" alt="image" src="https://github.com/user-attachments/assets/a21e74c6-b88a-4081-9e24-868a4b7f1328" />
>
  <br>
  <em>Figure 1: Initial workflow run with job-one and job-two running independently.</em>
</p>

### 2. Job Execution View

The job execution view shows the steps inside `job-one`. The steps run sequentially from top to bottom.

<p align="center">
  <<img width="1283" height="637" alt="image" src="https://github.com/user-attachments/assets/a3fbe2b0-4523-4a63-b735-0457210cb652" />
>
  <br>
  <em>Figure 2: Steps inside job-one execute sequentially.</em>
</p>

### 3. Workflow with a Job Dependency

After adding `needs: job-one` to `job-two`, the workflow ran `job-two` after `job-one` completed.

<p align="center">
  <<img width="1274" height="631" alt="image" src="https://github.com/user-attachments/assets/2b44097d-ba06-41e5-ac4c-001f01d6ef9f" />
>
  <br>
  <em>Figure 3: Job dependency showing job-two waits for job-one to finish.</em>
</p>

## Link of YouTube References (at least five references)

Automation Step by Step. (n.d.). *GitHub Actions step by step demo for beginners*. YouTube. https://www.youtube.com/watch?v=ylEy4eLdhFs

GitHub. (2026, March 16). *How to use GitHub Actions | GitHub for beginners*. YouTube. https://www.youtube.com/watch?v=BQrohJ3PT7I

KodeKloud. (n.d.). *GitHub Actions tutorial: Advanced concepts you should know (Part 1)*. YouTube. https://www.youtube.com/watch?v=E2RRxcq_08E

Learn With Mithran. (2026, July 22). *GitHub Actions Part 1—CI/CD, YAML, triggers & runners | GitHub Actions for beginners 2026*. YouTube. https://www.youtube.com/watch?v=FbV57lDXEbY

TechWorld with Nana. (n.d.). *GitHub Actions tutorial—Basic concepts and CI/CD pipeline with Docker*. YouTube. https://www.youtube.com/watch?v=R8_veQiYBjI

