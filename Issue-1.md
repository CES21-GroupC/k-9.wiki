# Copy the title of a mail [#4919](https://github.com/k9mail/k-9/issues/4919) 
## Issue Description
The issue chosen to be fixed is available in the following [link](https://github.com/k9mail/k-9/issues/4919) and the goal of the issue is for the user to be able to “Copy the title of a mail”. To achieve the goal of this issue, we need to implement a feature to copy to the clipboard, the subject of an email (from headers email) by long pressing on it.


Currently, the k9 app has a long press feature in the headers email that copies to the smartphone clipboard the content of what the user clicks on. At the moment the gives the possibility to only copy the email address “From”, the email address (or addresses) “To” and “CC” addresses (if there are any) to the clipboard. So this issue intends to give the user another possibility beyond the current options to copy that is the possibility to also copy the email’s subject.

## Requirements
To solve this issue, we would have to address these two requirements:
* As a user, I want to be able to copy an email subject from my received emails so that I can use it to paste it elsewhere.
* As a user, I want to be able to copy an email subject from my sent emails so that I can use it to paste it elsewhere.


![codefix1](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/ces3.png)
![codefix1](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/ces4.png)



In the figures above we can observe that when we long-press the subject headers, a toast informs the user that the current subject content was copy to the clipboard’s smartphone and is available to the user to paste.

## Design of the fix
![UseCases1](https://user-images.githubusercontent.com/52453479/117877923-15c87380-b29d-11eb-9e58-2b384bd007db.png)

The above use case diagram shows the available user actions. Before the fix, after opening the email, the user could only long-press to copy to the clipboard the email address(es) "From", email address(es) "To" and email address(es) "CC". After the solution is implemented the user can also copy the subject.

## Source code files/Fix source code 
The changes to the source code to implement this feature were applied in the one file called MessageHeader.java. The path to finding this file is the following “\app\ui\legacy\src\main\java\com\fsck\k9\view”.

![codefix1](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/ces1.png)

![codefix1](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/ces2.png)

In the method onFinishInflate(), we can observe that there are already listeners for ‘Long Click’ for the other information present in an email’s header. So, another listener was added to this method in order to listen for the subject content. In the method that the listener overrides called onLongClick it was added another if statement. This if has a condition that is triggered when the long click happens in the R.id.subject that corresponds to the subject header on the layout XML. Within the if condition there is a call to another method (onAddSubjectToClipboard) with the subject content has a parameter of the function call. This method onAddSubjectToClipboard what thas is that set the subject text (received as a parameter) to be available on the smartphone’s clipboard. Also, there is a toast that becomes visible to the user with another method call to the method createMessageForSubject that basically appends the subject content to an informative message. 

## Submit the fix
After finishing the fix, it was tested in an android emulator the solution. Afterward it was published the pull request ([#5296](https://github.com/k9mail/k-9/pull/5296)). This pull request was approved by the repository maintainer, that merged the changes into the main branch and closed the pull request.

The pull request submitted received a quick reply from the maintainer with some details to fix the pull request commit. 

![](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/pullv1.png)

The method that we previously implemented not always returned the value (mMessage.getSubject()) is not always returning the value that is displayed as subject, so we used mSubjectView.getText().toString() instead as the maintainer mentioned in the reply to the pull request.


![](https://github.com/CES21-GroupC/k-9/blob/doc_images/ImagesIssue/pullv2.png)

Additionally we modified the message that goes along with the toast, and that message is added in the strings resources.