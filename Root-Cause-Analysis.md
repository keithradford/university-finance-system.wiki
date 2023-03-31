We did some analysis on the [Requested Changes](https://github.com/keithradford/university-finance-system/blob/main/Project-Documents/Request%20for%20Changes%20from%20Client.pdf) to figure out and determine what the root cause of these changes were. We did not have many changes that were requested by our clients, but we did find a common thread across all our requested changes. 
## Diagram 1 Confusion
We determined our primary issue was **Confusion**. Across all of our issues, there was an element of confusion in each and every one of them. We were able to break this general problem into 4 major subcategories, these categories are:
1. Ignorance
2. Indecisiveness
3. Lack of Clarity
4. Missing Information

All of the above is described in more detail in the sections below. 
### Ignorance
We did not always think everything through properly, leaving the client confused as to why we made certain decisions. This primarily manifested itself with the statement that our system did not need admin users. This left our client confused and asking a completely valid question "What if something goes wrong, who will resolve it?". This is not something we had actually considered. We quickly realized that our previous decision was made through ignorance and lack of foresight, and quickly updated our requirement to include admin users. 
### Indecisiveness
Part of our Requirements Document had statements that we had not finished but had a couple of ideas for things that we wanted to do for them. These ideas were not communicated in our document however, so the Client had no clue what we were planning. The main example of this was when we indicated that we would be using a payment processor, but we did not indicate what payment processor, or even what options we were considering. This led to confusion for our client, who was left in the dark on this manner. We understand now that it is best to provide some options and not leave our client completely in the dark. 
### Lack of Clarity
Our document definitely suffered from lack of clarity in parts. Parts where we had our ideas fully formed in our heads, but we did not successfully communicate that to the client. The primary example of this was when we indicated that a requirement was that users would be able to choose their **Medium** for receiving notifications. To us, this made perfect sense, as we meant that the user could choose between receiving notifications via their email, or their phone via SMS. The client did not understand this clearly however, and asked for clarification on this matter. There is no reason this had to happen, as it is fairly self explanatory when sufficient information is provided. We have now updated our Requirements Document to specify what mediums the user can choose between
### Missing Information
We definitely did not include all relevant information in our Requirements Document, and our client noticed. The primary area in which we just didn't provide sufficient details was in security. The client came to us and asked about if we had any plans for encryption for the data of our application, and how we planned to safely store our user's payment information. This was a major oversight by us, as we could have communicated what our plans here were, but we simply forgot to include this vital information in our Requirements Document. We have updated our Document to provide this information in a clear and concise manner. 
# Diagram 1
The above information is represented in the Fish Bone Diagram below.
![FishBone Diagram](https://user-images.githubusercontent.com/104735181/225774685-b45d4a3c-1493-4f56-8911-4ce9817494c8.png)

## Diagram 2 Security
One of the common problems was due to the specifications around security. We are able to break this general problem into 3 categories:
1. Missing Deployment Information
2. Requirements Issue
3. User Experience

All of the above described in more detail below.
### Missing Deployment Information
Within the requirements specification it is mentioned the application will be deployed to the cloud but does not mention other information regarding the security of the deployment. The web application uses HTTPS to communicate that allows for secure communication of data.
### Requirements Issue
The requirements document is missing information that basic security protocols will be taken to ensure the safety of the system. Whether this includes at the code, or deployment level. Furthermore, the safety of third party payment systems is not taken into account when deciding on what payment systems would be available.
### User Experience
When making balancing security with user experience it is important to figure out the level of risk that is acceptable. Some of the security concerns regarding the automatic logout due to inactivity and third party payment systems are balancing user experience with risk. The client's risk appetite was less, therefore changing the requirements document to match their risk levels is important.
# Diagram 2
![FishBone Diagram 2](https://user-images.githubusercontent.com/46671961/229104903-d8590a1f-5ecc-420b-89d0-9e26c3f1b5e0.png)

