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

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f36cc35c-6196-4b5a-ac8d-66ef21c44a08" />


* Now click on `BuildPiper-UI` continue button.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/b4fa3d5f-755d-48f0-a284-9448f99f753d" />



* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: your-team-namebackend-db-dev-dev              # This name will come automatically
* Image Name: your-team-name-backend-backend-db/dev/dev       # This name will come automatically
* Deployment Name: your-team-name-backend-db-dev-dev          # This name will come automatically
* Desired Replica Count: 1                                    # This name will come automatically

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/bd7e3142-a7bc-4852-ac22-5bb2a70ce0e0" />


* **Scroll down in this page and click on `Add Access level`.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/96edbfcb-bad5-4f3e-b0e1-8b6ab1b0658f" />


* Ingress Type: Choosing it as Private as it is Database
* Port: 3306
* Name: sql-port
* **Then click on Add button**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/7910c190-47b3-4255-a0f6-b555dda04c05" />


* **Then click on Continue button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/7c6645ad-c127-4469-af5f-489ba46cc7b6" />


* **Fill the Required Details for Request Quota Section and click on Continue.**

* We will be updating values for Memory and CPU Quota.
* Request Memory Quota: 500
* Request CPU Quota: 500

* **Leave other values as default. For more information** [Click here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/setresource)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/dd5e5a6c-e808-4a06-8808-1c1679b99c72" />


* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/secrets&config)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a152b421-ec82-428f-b9ef-26b6d034c59f" />



* **Fill the Required Details for Mount Details Section and click on Continue.**

  * **Leave all values as default.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3e9f43da-9181-454c-abb5-aca2a5327155" />


* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](http://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/environmentvar)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/a4bd5e1d-e544-4b96-ab78-7a5dc3a15e6a" />


* **Fill the Required Details for Node And Service Affinity Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/affinity)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/83f2575b-09ab-423f-9766-034602056cbd" />


* **Fill the Required Details for Security Context Details Section and click on Continue.**

   * **Leave all values as default**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9d815ccb-44ad-4a77-a755-1f0dec5b1da0" />


* **Fill the Required Details for Tolerations And Priorities Section and click on Continue.**

   * **Leave all values as default**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0f521dcb-65d1-4973-a901-522beea97414" />



* **Fill the Required Details for Liveness/Readiness Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/setliveness)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/c93558a6-168e-4f92-8ee2-8df2a1aa8afb" />



* **Fill the Required Details for Lables/Annotations Section and click on Continue.**

  * **Leave all values as default. For more information** [Click Here](https://www.buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/labels)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/17057bbe-1dfa-4ad6-a2aa-ba352b4f077e" />



* **Fill the Required Details for Hooks Section and click on Submit.**

  * **Leave all values as default. For more information** [Click Here](buildpiper.io/documentation/docs/service-onboarding/BuildPiper%20Auto-Generated%20Manifest/preposthooks)

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/ed94f7cd-91bb-420c-8dba-abb309f1c102" />



* Now our Service Configs are completed to deploy Backend-DB Service

* **Let's deploy the image now to our cluster**
  * **Click on deploy icon.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/f3eab991-4f6f-4434-985b-2630c87f345e" />



* **Now select tag and Click on Trigger Deploy button.**
  * **tag: latest**

<img width="900" height="425" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/d93d7b15-7ea5-4261-bf52-0c68229503ca" />

* **For checking your deployment logs, scroll down and click on Deploy#{Build Number}. A new tab will open.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/92aeb682-1d7c-4c15-9777-218b16d70a1e" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/ad79fd86-9686-49a2-a763-6b19b6781ed1" />


* **Also, to check how the deployment is progressing you can click on `Monitoring Icon', which will tell the descriptive details regarding the MS getting scheduled and its related events**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/63f5008b-3bc1-430a-ade6-c8029ef6b25d" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/4ea2c0d5-4024-49cf-83d3-d67b48c01b82" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8eef2787-22dd-4730-ad68-48b3e98c0b48" />



* **Return to your old tab and see we have successfully deployed our Backend-DB Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/402c8100-f1ed-4aa0-abcd-50a4a5a5c46b" />



***

`Fantastic Team, We hope everyone has successfully completed the deployment of Backend-DB Service, now lets move to the next part of onboarding our Frontend Service.`