## 3.1.1. Create User
| Title  | Description |
| ------------- | ------------- |
| Name | CreateUser |
| Participating&nbsp;Actors | User |
| Goal | To provide User with a profile consisting of a unique username and contact information. |
| Trigger | Create a new user. |
| Precondition | User wants to use the application. |
| Postcondition | User has a profile and is able to use the application as a result. |
| Basic&nbsp;Flow | <ol><li>User selects to create an account.</li><li>User enters a unique username and contact information.</li><li>System creates an account for User.</li></ol> |
| Exceptions | **(3.1.1.00)** The chosen username is already in use:<ol><li>System informs User the chosen username is taken.</li><li>System prompts User to input a different username.</li><li>User inputs different username.</li></ol>**(3.1.1.01)** Required information is missing:<ol><li>System prompts User to fill in missing required information.</li><li>User fills in missing information.</li></ol>**(3.1.1.02)** Inputted information is invalid:<ol><li>System prompts User to fix inputted information.</li><li>User fixes inputted information.</li></ol> |
| Related&nbsp;Artifacts | [US03.01.01](../wiki/User-Stories#us-030101) |

## 3.2.1. Edit User Profile
| Title  | Description |
| :----- | :---------- |
| Name | EditUserProfile |
| Participating&nbsp;Actors | User |
| Goal | To update information about oneself. |
| Trigger | User clicks "Edit" button on his or her own profile details screen. |
| Precondition | User has changes to make. |
| Postcondition | User's profile is updated to reflect the changes made. |
| Basic&nbsp;Flow | <ol><li>User clicks "Edit" button on his or her own profile details screen.</li><li>System displays edit profile screen with User's current details.</li><li>User makes changes as desired</li><li>User clicks the "Save" button</li><li>System updates User's details and returns to User's profile details screen.</li> |
| Exceptions | **(3.2.1.00)** Required information is missing:<ol><li>System prompts User to fill in missing required information.</li><li>User fills in missing information.</li></ol>**(3.2.1.01)** Inputted information is invalid:<ol><li>System prompts User to fix inputted information.</li><li>User fixes inputted information.</li></ol> |
| Related&nbsp;Artifacts | [US03.02.01](../wiki/User-Stories#us-030201) |

## 3.3.1. View User Profile
| Title  | Description |
| :----- | :---------- |
| Name | ViewUserProfile |
| Participating&nbsp;Actors | User |
| Goal | To display details about a given user. |
| Trigger | Click on a displayed username or a "View Your Profile" button. |
| Precondition | The user exists. |
| Postcondition | Details about the selected user are displayed.  |
| Basic&nbsp;Flow | <ol><li>User clicks on a displayed username or the "View Your Profile" button.</li><li>System displays the profile details screen for the relevant user.</li></ol> |
Exceptions | **(3.3.1.00)** A server connection cannot be established:<ol><li>System informs User his or her list of tasks will be made available the next time a server connection is established.</li></ol> |
| Related&nbsp;Artifacts | [US03.03.01](../wiki/User-Stories#us-030301) |
