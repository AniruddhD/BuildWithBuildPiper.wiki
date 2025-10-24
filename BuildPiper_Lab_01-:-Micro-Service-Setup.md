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

* **As a first step In our Application Section , We need to go to the Services Section and click on `Create Service` button.**


![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/1-svc.png)


*  **Choose the Service Name that you want to have and click on Save & Continue.**


   * **Name of Your Service should be `<your-team-name>-backend-db`**. eg: team1-backend-db

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/2-svc.png)

*  **Now Select `Environment` and `User Group Access` that you want to give to the service and click on Save & Continue.**

   * **Environment: dev**
   * **User Role Group: DEVOPS**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/3-sc.png)

* **Now you are at Service Home Page where you can choose all the steps you want to perform on this service.**

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/4-svc.png)

**`Pretty Good Everyone, We have onboarded a Service under the application, now it's time to build and deploy it. Let's move to next part where we gonna configure both build and deploy details of the MicroService.`**