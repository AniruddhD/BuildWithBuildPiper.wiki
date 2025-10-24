# Micro-Service Setup

In this workshop the prime motive is to cover the MS's LifeCycle from developers end to the end user sitting in public. For this, we have taken a 2-tier application where one is `frontend-app` and one is `backend-database`. The code lies in [Repo Link](https://github.com/OT-TRAINING/BuildWithBuildPiper)

So in layman terms we will be having 2 MicroService. And for each MS we have to build & deploy them separately and make sure these are connected with each other.

# Lets' Begin

**In this section of the lab, we'll onboard the Backend-DB Service.**

* Onboard the Backend-DB service under your team-application

## Before You Begin

### Prerequisites

* Your-Team-Application
* Environments

### Step 1

* **As a first step In our Application Section , We need to go to the Services Section and click on `Add Service` button.**


<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/0fef05d6-5868-474a-9155-51ed7c806a69" />


*  **Choose the Service Name that you want to have and click on Save & Continue.**


   * **Name of Your Service should be `<your-team-name>-backend-db`**. eg: team01-backend-db

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/891e3b7b-f9d9-4a66-bb76-f60554ebaf0d" />

*  **Now Select `Environment` that you want to give to the service and click on Save & Continue.**

   * **Environment: dev**

<img width="1920" height="912" alt="image" src="https://github.com/user-attachments/assets/9369895a-ff25-4b4a-a64f-3204f77e255f" />


* **Now you are at Service Home Page where you can choose all the steps you want to perform on this service.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/4-svc.png)

**`Pretty Good Everyone, We have onboarded a Service under the application, now it's time to build and deploy it. Let's move to next part where we gonna configure both build and deploy details of the MicroService.`**