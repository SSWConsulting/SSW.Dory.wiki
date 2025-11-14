To effectively work with Power Automate flows, whether for new development or modifying existing flows, it is important to follow these essential steps:

### 1. Get access to SSW Dory's Power Apps

In order to get access to Dory's Power Automate solution, you need to get access to all of SSW's Power Automate solutions.  
1. Follow the steps on this page: [Azure Devops | SSW2 | Wiki | How To Develop and Deploy Power Apps Solution With Azure DevOps](https://dev.azure.com/ssw2/SSW.CRM/_wiki/wikis/SSW.CRM.wiki/136/How-To-Develop-and-Deploy-Power-Apps-Solution-With-Azure-DevOps)

You can request access to any of the following 3 environments - but usually only the Development one is enough:

  - `SSW Development` ( Where we develop or modify existing flows )
  - `SSW UAT` ( Where we deploy our flows through the pipeline to test them before deploying them to production )
  - `SSW Production`  

<img width="956" alt="Environment" src="https://github.com/SSWConsulting/SSW.Website/assets/71385247/a9686a0a-2c89-480e-a62a-edbe66b2073b">

**Figure: Accessible environments on Power Apps**

### 2. Choose the right solution:
We use the following solution for our flows
- `SSW.Dory` 

<img width="1725" alt="image" src="https://github.com/SSWConsulting/SSW.Dory/assets/41951199/27597db1-42b0-4adc-965e-a4552bdd6d22">

**Figure: Steps to get on to `SSW.Dory` solution**

### 3. Flows
Currently, we are using the following flows for our solution:
 - `SSW.Dory`
    This is responsible for controlling all the flows

 - `SSW.Dory.Emailing`
This is responsible for sending email notifications to the targeted people

 - `SSW.Dory.GitHub`
    This is responsible for finding PRs in SSW GitHub repos that have been open for longer than a certain period of time

 - `SSW.Dory.SharePoint`
    This is responsible for finding SharePoint pages that have been left checked-out

<img width="1725" alt="image" src="https://github.com/SSWConsulting/SSW.Dory/assets/41951199/0c43eb3c-c0f3-4ed8-bd2b-7de6e5933ca1">

**Figure: Flows in the solutions**

### 4. Deployment 
We are using CRM pipeline to deploy the `SSW.Dory` solution, Please follow the steps mentioned on - https://dev.azure.com/ssw2/SSW.CRM

## Watch the demo:
[<img width="1000" alt="image" src="https://github.com/SSWConsulting/SSW.Dory/assets/41951199/88249a52-58b6-4967-a47c-90b82a20b7c6">
](https://www.youtube.com/watch?v=18gMandC6DI)
