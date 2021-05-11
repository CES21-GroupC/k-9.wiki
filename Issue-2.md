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
![Antes da resolução](https://user-images.githubusercontent.com/52453479/117747741-a0aa5f00-b206-11eb-8e62-ca4266f12a78.png)
![Depois da resolução](https://user-images.githubusercontent.com/52453479/117747739-a011c880-b206-11eb-97fd-b1b8e9665c9a.png)

-Falta Pequeno texto sobre os diagramas

# Source code files/Fix source code
![image](https://user-images.githubusercontent.com/52453479/117746176-e0237c00-b203-11eb-9d8f-f17bf89c3034.png)
-Falta Pequeno texto

# Submit the fix.
-Falta