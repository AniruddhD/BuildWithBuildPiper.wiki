**In this section of the lab, we'll be starting with configuring Build and Deploy Details.**

* Build Details of Backend-DB service
* Deploy details of Backend-DB service
* Deploy Backend-DB service on K8s Cluster
* Validate deployment of Backend-DB service

## Before You Begin

### Prerequisites

* Backend-DB Service

## Step 1

### Build Image Configuration for Backend-DB Service:

*  **It's time when we can start working with `Configure Build` part.**

* **Scroll down and Click on `Configure Build` button that is placed on center.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3997304d-dd68-4172-a4da-85d15838d64c" />


* **Fill the required details for `Source Details` section and click on Continue.**

  * **GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git**
  * **Branch: Main**
* **Build Context: .**
* **Please Enter Docker File Path with respect to build context: DockerFile.mysql**
* **Image Name: Leave that as default value # This name will come automatically .**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f82dd54e-2a6e-4ad0-9b0d-10f1908643a0" />


* **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/aa1e50ea-d9bd-4de3-8ee5-e18d08996e8a" />


* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f557a11b-f5e6-47d8-a86b-061deac4dd8a" />


* **Now your job is ready for building the Image.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0f55db57-2d0f-4fff-b21b-72bd154b3a23" />


* **Now Click on `Build` icon.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/6cdd92d6-b7f4-4da7-b916-9e078b01f299" />


* **Now click on `Trigger Build` button to build job for Backend-DB Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2abe4529-57f1-4c6f-83e9-c5ffe641d335" />


* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/399fe84b-90df-4355-a56e-88ae2dccc46c" />


* **As we saw that our Build Job completed successfully, Now we can move to create the Job for Deploy docker image.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b3e08cb8-42fa-4c3a-a530-853d19cc8e08" />


## Step 2

### Deploy Details Configuration for Backend-DB Service:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So retuen to your previous tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/676967bb-43d1-4817-b22b-54f8819c0f17" />


* Now click on `BuildPiper-UI` continue button.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a2260c4e-070f-4393-8b84-7fb3af29f960" />


* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: your-team-namebackend-db-dev-dev              # This name will come automatically
* Image Name: your-team-name-backend-backend-db/dev/dev       # This name will come automatically
* Deployment Name: your-team-name-backend-db-dev-dev          # This name will come automatically
* Desired Replica Count: 1                                    # This name will come automatically

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f78d5c99-b544-4c95-89b4-8ba407bc74fb" />

* **Scroll down in this page and click on `Add Access level`.**
* Ingress Type: Choosing it as Private as it is Database
* Port: 3306
* Name: sql-port
* **Then click on Add button**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/dc5ce3be-532c-458f-8ad8-42b7e0cde8e1" />

* **Then click on Continue button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/23feae54-c7a9-4a20-867e-2a967e889eb8" />

* **Fill the Required Details for Request Quota Section and click on Continue.**

* We will be updating values for Memory and CPU Quota.
* Request Memory Quota: 500
* Request CPU Quota: 500

* **Leave other values as default. For more information** [Click here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/setresource)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2d82edf0-b358-4520-89a7-ab2a38312087" />

* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/secrets&config)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/424fd337-d39c-47c5-839b-d8a5763b5dba" />

* **Fill the Required Details for Mount Details Section and click on Continue.**

  * **Leave all values as default.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b05aa623-e8db-45b3-8cfe-037228ade3df" />


* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](http://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/environmentvar)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/7c848c6c-28fa-4cc7-b911-0e4bddf7ad6a" />


* **Fill the Required Details for Node And Service Affinity Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/affinity)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0cab5b48-8d73-4db3-8bc0-d44a76da2b67" />

* **Fill the Required Details for Security Context Details Section and click on Continue.**

   * **Leave all values as default**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8337388a-f1f2-4c2f-81be-010b0c94b744" />


* **Fill the Required Details for Tolerations And Priorities Section and click on Continue.**

   * **Leave all values as default**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/d02b174d-678c-47a5-9baf-2adcfa7c7552" />


* **Fill the Required Details for Liveness/Readiness Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/setliveness)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/83827a3b-1336-41af-995b-2bff0a8fd9fd" />


* **Fill the Required Details for Lables/Annotations Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/labels)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2db49bbf-bc3c-4d6e-8b10-2bebfe9d0ae1" />


* **Fill the Required Details for Hooks Section and click on Submit.**

  * **Leave all values as default. For more information** [Click Here](buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/preposthooks)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a10f27da-dbca-4251-b2d2-5f0133aef004" />


* Now our Service Configs are completed to deploy Backend-DB Service

* **Let's deploy the image now to our cluster**
  * **Click on deploy icon.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/e776ddb3-5880-472d-ae00-1261a2686bb9" />


* **Now select tag and Click on Trigger Deploy button.**
  * **tag: latest**

<img width="900" height="425" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/d93d7b15-7ea5-4261-bf52-0c68229503ca" />

* **For checking your deployment logs, scroll down and click on Deploy#{Build Number}. A new tab will open.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8b4277a6-2bd9-4916-a608-54327a6d21ce" />


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3b283ad4-9da6-4ee2-b839-812579922e9f" />


* **Also, to check how the deployment is progressing you can click on `Monitoring Icon', which will tell the descriptive details regarding the MS getting scheduled and its related events**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0ebb6582-27f2-4c3f-a05c-8d5a2e7690c0" />


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/92bbed77-7885-47e2-a58c-46f93a58d64d" />


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/d85a1203-cd61-49e7-96b8-d373f748fa49" />


* **Return to your old tab and see we have successfully deployed our Backend-DB Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/61ebad05-983a-4452-a3b1-39bc18259919" />


***

`Fantastic Team, We hope everyone has successfully completed the deployment of Backend-DB Service, now lets move to the next part of onboarding our Frontend Service.`