# Initial Plan
![Architecture](https://user-images.githubusercontent.com/104735181/222592345-d89a897a-262c-4ea1-a7a1-57aa43ba236b.png)



The diagram above shows our planned architecture for the University Finance System. The Students will be using our Web Client (which is built with NextJs) to access our program. They will use UVic authentication to verify who they are and to access their account information. All other requests will be directed to our web service API. This API is being made with tRPC. This API will be the hub to interact with all the other services that our program needs to work. This includes UVics systems, a Third Party Payment Provider, and an Email Microservice. This Microservice serves to send emails to our users to remind them of upcoming payments. The API will also be connected to a central Postgres database that holds user information for the finance system.

# Revised Plan
This above was our original plan. Since then, we have received requests to make a number of changes. These requested changes along with the new Requirements Document can be seen in the Project Documents folder. Below you can see the change we made to our architecture. The main changes here are that we added an administrator user, who will be able to make changes to the system manually, and we removed the third party payment provider, as we have elected to not store payment information or process payments through this system. 

   
![Updated Architecutre](https://user-images.githubusercontent.com/104735181/222592322-c5de941a-e933-4808-ab75-60e7dac36f14.png)

# Final Revision
Below shows our final revision to our architecture model. The main change here was the removal of the external email provider. The client had mentioned to us that they had changed their mind about the external email provider. They no longer desired to have notifications to the users/students to be a desirable feature that they wanted to invest in. For this reason, we have removed it from our architecture design.

![Architecture](https://user-images.githubusercontent.com/104735181/230507249-676cdafd-60f4-45ba-852c-663f0b08fbc9.png)

