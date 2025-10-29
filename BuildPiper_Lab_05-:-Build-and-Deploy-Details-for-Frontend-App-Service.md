**In this section of the lab, we'll configure Build and Deploy Details for Frontend-App Service.**

* Build Details of Frontend-App service
* Deploy details of Frontend-App service
* Deploy Frontend-App service on K8s Cluster
* Validate deployment of Frontend-App service

## Before You Begin

### Prerequisites

* Backend-DB Service Up and Running
* ConfigMap deployed in respective environments

### Step 1

### Build Image Configuration for Frontend-App Service:

*  **It's time when we can start working with `Configure Build` part.**

* **Scroll down and Click on `Configure Build` button that is placed on center.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8187b897-60b0-41a7-81f0-00f939742f65" />



* **Fill the required details for `Source Details` section and click on Continue.**

  * **GIT URL: Spring-App : https://github.com/OT-TRAINING/BuildWithBuildPiper.git**
  * **Branch: Main**
* **Build Context: .**
* **Please Enter Docker File Path with respect to build context: Dockerfile**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/4e23dec2-7b4f-43bc-8c2a-76db8afbcc32" />


 **Fill the required details for Env Variable section and click on Continue.**

  * **We are leaving it default for now by setting it to no and click on `Continue` button.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5ebc1b8e-1476-469c-a5bf-cf51b9d2862c" />


* **Fill the required details for Hooks section and click on Submit.**

  * **We are leaving it default for now by setting it to no**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9111819b-5adf-4966-a404-01c432ccc89c" />



* **Now your job is ready for building the Image.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/d9bb7335-85b3-4b0a-b056-74726bcf6bac" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/46509d3e-1b06-459e-b595-03c1a519f983" />



* **Now Click on `Build` icon.** And, click on `Trigger Build` button to build job for Frontend-App Service.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/8418421a-5e57-406a-a218-49807d25dd6d" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/ef427395-2799-49c4-a614-22316a793033" />


* **Scroll down and Click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image Job By clicking on `Build#1`you will lend to a new page.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/c90581ef-fd43-4694-a983-8a266e2dc4b4" />


* **As we saw that our Build Job completed successfully.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/41ea98de-f7c3-4555-8e83-8d168c04fed8" />



* **And successfully, we have configured the Build Config and Build our Frontend-App MS.**

### Step 2

### Deploy Details Configuration for Frontend-App Service:

* **To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So retrun to your previous tab for BuildPiper-UI section.**
  * **Scroll down and click on `DEPLOY DETAILS`**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5396b312-06e1-4e43-94c6-2f94803db7d8" />


* **Fill the Required Details for Access Level Section and click on Continue.**

* Service Name: your-team-name-frontend-app-dev-dev              # This name will come automatically
* Image Name: your-team-name-frontend-app/dev/dev                # This name will come automatically
* Deployment Name: your-team-name-frontend-app-dev-dev           # This name will come automatically
* Desired Replica Count: 1                                       # This name will come automatically

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/18f21482-8385-4cf6-b4a7-235f5f5c2dca" />


* **Scroll down in this page and click on `Add Access level`.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/cf1ac51a-8344-4986-bf8e-89fbf283bc01" />


```bash
* Ingress Type: Choosing it as Public as it has to be exposed publically
* Name : frontend-port
* Select Ingress : public
* What is URL : your-team-name-frontend-app.mygurukulam.org
* What is the Expose Path : /
* Port: 8080
* Target Port : 8080
```
* **Then click on Add button**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/849e9c90-9976-4612-aa34-29b4ea3c6af6" />


* **Then click on Continue button.**


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/9e7cb8a7-38c7-4386-a69d-b9a6a2ce8386" />



* **Fill the Required Details for Request Quota Section and click on Continue.**
     * We will be updating values for Memory and CPU Quota.
     * Request Memory Quota: 1500
     * Request CPU Quota: 1500
     * Limit Memory Quota: 1000
     * Limit CPU Quota: 1000

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/735ca82e-c41c-4951-9984-d9dcc46d8a04" />


* **Fill the Required Details for Configuration & Secrets Section and click on Continue.**

  * **Select Define from ConfigMap**
  * Now, select the config map which you have deployed from the drop down.
  * In Volume Mount path placeholder, append `/etc/app/config/`

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2d2e29ce-c928-43d6-b8c6-8d08b7506bab" />


Fill the Required Details for Mount Details Section and click on Continue.

**Leave all values as default.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0a797e11-3c6b-4133-a6c6-d816c4f55d8e" />


* **Fill the Required Details for Env variables Section and click on Continue.**

  * **Select Define Raw Key Value Pairs**
  * In key placeholder, append `SPRING_CONFIG_LOCATION`.
  * In Value placeholder, append `/etc/app/config/`.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/1a40e3ad-fc8b-4e8c-b249-ae36552d85f3" />



* **Now keep the all the fields as default values and move to save the deploy details for the MS.**


* Now our Service Configs are completed to deploy Frontend-App Service

* **Let's deploy the service now to our cluster**
  * **Click on deploy icon.**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/5d4e4665-6621-47fd-b70b-76d82a2ba756" />




* **Now select tag and Click on Trigger Deploy button.**
  * **tag: latest**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3c07bd2b-5166-48c2-a563-8bb1dcdfae94" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/3810f48b-9cc4-48bf-b0b4-c1169b389594" />



* **Also, to check how the deployment is progressing you can click on `Monitoring Icon', which will tell the descriptive details regarding the MS getting scheduled and its related events**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/ef5bd1c3-42bd-4d75-88c4-de3d2c05ebdd" />



* **Also, to check how the deployment is progressing you can click on `Monitoring Icon', which will tell the descriptive details regarding the MS getting scheduled and its related events**

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/31527564-d5b6-4d62-99c1-8602a5539799" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/463931f7-4e77-472f-a71c-1ff69cea0871" />



* Finally, access your application with your public endpoint URL <your-team-name-frontend-app.com>

![](https://github.com/OT-TRAINING/BuildWithBuildPiper/blob/blob/images/43.png)

***I hope everyone, had fun : Happy Learning***