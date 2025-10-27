**In this section of the lab, we'll be setting up the pre-requisite need before deploying the Frontend-App Service.**

* Onboarding the ConfigMap for Dev Environment
* Deploying ConfigMap on Dev Environment

## Before You Begin

### Prerequisites

* Backend-DB Service up and running

## Step 1

* Create a file in your system and name it as `<your-team-name-application.properties>`. And paste the below content :

```bash
spring.datasource.url=jdbc:mysql://{your-team-name}-backend-db-dev-dev:3306/springbootdb.
spring.datasource.username=admin
spring.datasource.password=admin123
spring.jpa.hibernate.ddl-auto=update
spring.datasource.driver-class-name =com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect
```

**Note: The endpoint of the Backend-DB in this file will be the service name of Backend-DB Service, which you can find in the deploy details of your Backend-DB.**


* Now go to environment overview section and click on the respective environment. You will see a complete dashboard, listing you all the services and other categories as well

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/36382939-3626-4f18-b170-db0580b1ec3d" />

.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/0aad9325-e265-4446-aa6e-17269bc6b197" />


* Select `Config Maps` section. You will see the below dashboard. And Click on Add Config Map.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/79380000-e923-48dd-84cb-fda647ef88d2" />


* Now, we need to fill the following details for deploying the ConfigMap :

    * Config Name : your-team-name-application-properties
    * ConfigMap Strategy : Upload a file against a key
    * Key : application.properties
    * Upload a file section : Upload a file which we created above

And this is how your section gonna look like. Click on `Save` and the ConfigMap will get deploy.

<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/531b3fc7-c60a-467f-b705-6f99fa55aa9f" />


<img width="900" height="425" alt="image" src="https://github.com/user-attachments/assets/2c0aa48f-2b9a-4d7f-9054-07c752ed9ac4" />



`Would anyone like to tell why we did the above activity, before proceeding with the Frontend-App ??`








