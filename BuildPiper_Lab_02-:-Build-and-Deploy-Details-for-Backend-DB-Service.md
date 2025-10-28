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

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b3ed8e3d-51b8-444f-92b5-93800d663b6b" />


* **Fill the required details for `Source Details` section and click on Continue.**

  * **GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git**
  * **Branch: Main**
  * **Build Context: .**
  * **Please Enter Docker File Path with respect to build context: Dockerfile.mysql**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f5e05cee-0300-4b6e-ad35-9cced605c81a" />



* **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b46d7a66-c526-41df-9cca-31e6ae733a96" />



* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2b21cb9e-dc4f-4a31-883c-3e439e85aa93" />



* **Now your job is ready for building the Image.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8da4320d-960e-4878-b78d-aa9ae2f8443b" />


* **Now Click on `Build` icon.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9e7f451a-dbc2-429e-b17e-d2a116f0009f" />



* **Now click on `Trigger Build` button to build job for Backend-DB Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f3dd6159-4a12-4a72-815c-2d1518ef6648" />


* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job.By clicking on `Build#1`you will lend to a new page.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9e83195e-907e-4fb9-812b-1701b4be20e8" />



* **As we saw that our Build Job completed successfully, Now we can move to create the Job for Deploy docker image.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5d06674c-13cd-4d9e-ab45-3e16788dfd82" />


## Step 2

### Deploy Details Configuration for Backend-DB Service:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So retuen to your previous tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a508d33d-8ebc-4dea-b31c-6010f2a3cb8c" />


* Now click on `BuildPiper-UI` continue button.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/4c89bc0f-7d71-4a6c-8547-4c66480f0635" />


* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: your-team-namebackend-db-dev-dev              # This name will come automatically
* Image Name: your-team-name-backend-backend-db/dev/dev       # This name will come automatically
* Deployment Name: your-team-name-backend-db-dev-dev          # This name will come automatically
* Desired Replica Count: 1                                    # This name will come automatically

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/7a9e9900-4f7e-43cd-9c6c-d9bcfa36c712" />


* **Scroll down in this page and click on `Add Access level`.**
* Ingress Type: Choosing it as Private as it is Database
* Port: 3306
* Name: sql-port
* **Then click on Add button**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5b568763-33b9-447e-bd65-7c029e06938b" />


* **Then click on Continue button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9035e8e4-d608-445f-bc21-f6a77b03b59a" />


* **Fill the Required Details for Request Quota Section and click on Continue.**

* We will be updating values for Memory and CPU Quota.
* Request Memory Quota: 500
* Request CPU Quota: 500

* **Leave other values as default. For more information** [Click here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/setresource)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/052fcff4-4966-48fd-b76b-23078ee75a31" />


* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/secrets&config)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/bf194619-1341-4b80-adb0-6d078b2dae20" />


* **Fill the Required Details for Mount Details Section and click on Continue.**

  * **Leave all values as default.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/61257972-3e82-4778-a7b4-956e9854a159" />



* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](http://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/environmentvar)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f4f8f07d-299b-4739-8987-a63ce8348b9f" />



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


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/43b7b54b-6b2c-4e1c-94b7-beeac4f0abe4" />


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/d85a1203-cd61-49e7-96b8-d373f748fa49" />


* **Return to your old tab and see we have successfully deployed our Backend-DB Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/61ebad05-983a-4452-a3b1-39bc18259919" />


***

`Fantastic Team, We hope everyone has successfully completed the deployment of Backend-DB Service, now lets move to the next part of onboarding our Frontend Service.`