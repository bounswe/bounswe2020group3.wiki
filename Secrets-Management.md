For keeping secrets safely **(key-value pair)** we used in our project, we’ll use the **AWS Secrets Manager**. By using this service, we will store our key-value pairs in it.

* Log in as an IAM user and go to console. [https://console.aws.amazon.com/iam/home](https://console.aws.amazon.com/iam/home)
* Then go to the **Secrets Manager** service page.
* Click the ‘EnvironmentVars’.

  ![secrets manager](https://github.com/bounswe/bounswe2020group3/blob/master/document_images/secrets.png)
* At the Secret value area, you can add a new key-value secret pair.

   ![secret-key-value](https://github.com/bounswe/bounswe2020group3/blob/master/document_images/secret-key-value.png)
* After adding a new secret, we can reach it by using Secret ARN in Secret details.
    ```
    arn:aws:secretsmanager:us-east-2:190425834924:secret:EnvironmentVars-tJG4Jy:{Secret Key}::
    ```


After these steps are followed, we need to add this secret to your container in ECS.  For applying this to our container, we will add a secret with ARN to the task-definition.json file in the backend folder. There is a **secrets** property in it. Add ARN into it.
    
  ![task-definition-secret](https://github.com/bounswe/bounswe2020group3/blob/master/document_images/task-definition.png)

  ```
  secrets:[
           ...,
           {
             "valueFrom":"arn:aws:secretsmanager:us-east-2:190425834924:secret:EnvironmentVars-tJG4Jy:{Secret Key}::",
             "name":{Secret Key}",
           }
          ]
   ```



After the new deployment process is done, our container will have them, and our image running in it will be able to use these secrets in a secure way.
