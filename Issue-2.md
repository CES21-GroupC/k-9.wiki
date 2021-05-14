# Feature: confirm before send [#5065](https://github.com/k9mail/k-9/issues/5065) 
## Issue Description
The issue chosen to be fixed is available in the following [link](https://github.com/k9mail/k-9/issues/5065) and the goal of the issue is for the user to be able to confirm before sending an email. This is because there are several reports of peopling miss tapping the send button when they want to touch in for example to add an attachment. There are several proposed solutions like require long-tapping, or displaying a swipe-to-send modal, or displaying a simple Yes/No modal. We decided to go with the simple Yes/No modal.

## Requirements
To solve this issue, we would have to address these two requirements:
* As a user, I want to be able to confirm before sending a new email so that I don't send the email by mistake.
* As a user, I want to be able to confirm before responding to an email so that I don't send the email by mistake.

![Screenshot_1620696647](https://user-images.githubusercontent.com/52453479/117745047-a5204900-b201-11eb-80a6-27c126f69099.png)
![Screenshot_1620696652](https://user-images.githubusercontent.com/52453479/117745050-a6517600-b201-11eb-8d9e-7c2ff0628775.png)

In the figures above we can see that when we press the send email button, a confirmation modal will appear. If the user selects yes, then the email will be sent otherwise, it will go back to the email body screen as he was before clicking the send button.

# Design of the fix
![Antes da resolução](https://user-images.githubusercontent.com/52453479/117747834-d18a9400-b206-11eb-9428-ad246074490e.png)

These are the before-the-fix steps that each user needs to do before sending an email. As shown in the above diagram, the user needs to create the email by inserting the destination email, the email subject, the email body, and any attachments. After this, he only needs to click the send button.

![Depois da resolução](https://user-images.githubusercontent.com/52453479/117747739-a011c880-b206-11eb-97fd-b1b8e9665c9a.png)

After solving the issue, the user needs to do the same steps as before, but this time there is an additional step of confirming before sending the email.

# Source code files/Fix source code
![image](https://user-images.githubusercontent.com/52453479/117746176-e0237c00-b203-11eb-9d8f-f17bf89c3034.png)

It is possible to see that the solution is simple as it gets. We looked in the code where the email was being send and replace that code with a dialog. The file was "src\main\java\com\fsck\k9\activity\MessageCompose.java" and in line 991 there was and call to a function to check the email before sending it. We replaced that with the dialog, and if the user clicks yes, then it will send otherwise, it will cancel and close the dialog.

# Submit the fix.
After finishing the fix, it was tested in an android emulator the solution and afterward it was published a pull request ([#5297](https://github.com/k9mail/k-9/pull/5297))