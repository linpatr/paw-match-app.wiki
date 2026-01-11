We collect and use data according to the seven Privacy by Design guidelines developed by Dr. Ann Cavoukian.

### 1. Proactive not reactive; preventative not remedial

Our design document includes a risk analysis section listing potential issues such as weak passwords and fraudulent accounts. Before deployment, we plan on proactively addressing these issues with measures such as requiring a user to have a strong password with letters, numbers, and special characters, as well as verify their accounts via email or phone. 

### 2. Privacy as the default setting

To implement privacy as the default setting, we will only take the necessary amount of information needed to verify a user’s identity as a potential pet owner. The storage of data such as name, email, birth date, and phone number will be clearly communicated to the user, as will its intended purpose (i.e making sure they are a real person, helping them recover their account information, etc). Furthermore, data collection will be limited only to what is needed. As a stretch goal, users will be able to delete their accounts, permanently wiping in all of their personal information from the application’s database; however, this will not be present in the minimum viable product.

### 3. Privacy embedded into Design

Privacy will be embedded into the design in multiple ways. Only authorized administrative users will be able to access a person’s data, and it will only be used when required, such as for the purposes listed in point 2. It will not be available to the average end user. Furthermore, to prevent data leaks and potential database hacks, user information will be protected via bcrypt.

### 4. Full functionality

Privacy will both be fully implemented into the application and also will not compromise program functionality for the end user. While a user’s data will be fully protected, they will not have to jump through hoops such as having to strenuously verify their identity every time they log in to the application. Functionality will be maintained in such a way that a user is not inconvenienced while their privacy is also fully guaranteed.

### 5. End-to-end security
Security will be guaranteed for a user through the application’s entire lifetime. Passwords and our data stored in our database will be protected through hash encryption via bcrypt, and we will take responsibility for its safety. At the end of the application’s life cycle, all user data will be permanently deleted; none of it will be kept in any sort of database owned or managed by us.

### 6. Visibility and transparency
A user will at any time be able to request all data we store without having to jump through hoops to get it. We promise full visibility and transparency when it comes to what is stored and what its purposes are. If a user also wishes to delete their data, they will be able to request such a thing at any time and, after verifying it is truly them, any and all data we store in our database will be wiped out permanently.

### 7. Respect for user privacy

A user will be provided a comprehensive and exhaustive list of what their data will be used for and what type of data is collected. They will be asked to consent to this so their privacy is respected; nothing will happen without their express permission. If at any time they wish to see what data we have on hand, they will be able to request it after a verification process.
