## 3.1. Display Profile
| Title  | Description |
| ------------- | ------------- |
| Name | DisplayProfile |
| User Story  | [US03.01.01](../wiki/User-Stories#us-030101) |
| Participating Actors | User |
| Goal  | User has a profile with username and contact information. |
| Trigger | Create a new user. |
| Precondition  | New user wants to sign up.  |
| Postcondition  | New user signed up and has a profile.  |
| Basic Flow  | 1. User selects to create a new user<br>2. New user credentials are filled in by user<br>3. User opts to be a TR or a TP<br>4. The user is added to the system |
| Exceptions  | **3.1.00 - The username already exists**<br>1. System informs user that the username already exists<br>2. User picks a different username<br>**3.1.01 - Missing information**<br>1. User is prompted with options to fill in missing information<br>2. User adds missing information<br>**3.1.02 - Invalid information**<br> 1. User is prompted with options to fix information<br>2. User fixes missing information |


## 3.2. Edit Profile
| Title  | Description |
| ------------- | ------------- |
| Name | EditProfile  |
| User Story  | [US03.02.01](../wiki/User-Stories#us-030201) |
| Participating Actors | User |
| Goal  | User edits contact information in their page. |
| Trigger | User chooses 'Edit' option. |
| Precondition  | User knows what information they want to change. |
| Postcondition  | User's contact information changes are saved.  |
| Basic Flow  | 1. User selects 'Edit' on their account<br>2. User makes changes as desired<br>3. User submits the changes by clicking 'Submit'<br>4. Changes are saved and reflected by the app |
| Exceptions  | **3.2.00 - Missing information**<br>1. User is prompted with options to fill in missing information<br>2. User adds missing information<br>**3.2.01 - Invalid information**<br> 1. User is prompted with options to fix information<br>2. User fixes missing information  |

## 3.3. Retrieve User Information
| Title  | Description |
| ------------- | ------------- |
| Name | RetrieveUserInformation  |
| User Story  | [US03.03.01](../wiki/User-Stories#us-030301)  |
| Participating Actors | User  |
| Goal  | View contact information of a user.  |
| Trigger | User clicks on a displayed username. |
| Precondition  | User wants to see the contact information of another user.  |
| Postcondition  | User is shown contact information of a user.  |
| Basic Flow  | 1. User clicks the username of another displayed user<br>2. The displayed user's profile is shown with contact information  |
Exceptions | **3.3.00 - No connectivity**<br>1. System informs user that profile information is currently not available |