Small fixes to text, e.g. to fix a typo, can be quickly made within the web browser using the steps below.  We suggest to use the [full authoring via Codespaces](GitHub-Codespaces-for-Authors) if you are changing anything more significant, so that you can preview your edits.

As an example, an issue was created that pointed out a typo of a single character.  This should be an easy fix within the browser.

![image](https://github.com/user-attachments/assets/600d83a7-7513-4cb5-bc68-62485ee3af74)


1. From the main repository page, select the directory for the book you are fixing the typo in. This was Linear Algebra, so we'll go there.

![image](https://github.com/user-attachments/assets/f1cdfdb6-f6f7-457a-b07f-e26b5bfe74c9)

2. Navigate down the file structure to the source file.  First click on `source`, then the relevant module (in this case applications), then the section.

![image](https://github.com/user-attachments/assets/3d4d2d70-41ab-4690-93d1-9465ec40ba97)


3. Either scroll through the source, or use the search function (CTRL+F or CMD+F in most browsers) to find the line of code you need to fix.  Take note of this line number!

![image](https://github.com/user-attachments/assets/670d72de-7468-4e31-a742-6114023ea553)

4. In the top right, hit the pencil icon to edit the file.

![image](https://github.com/user-attachments/assets/d1491848-bb06-42de-a330-1fb1e8fc6f71)

5. Scroll down to the line number you noted, and make the change.  Then hit the green "Commit changes" button in the top right.

![image](https://github.com/user-attachments/assets/f1994813-c7fd-4098-8052-2fda1746442a)

6. Enter a commit message.  Usually something short like "Fix typo" is fine, but if you do something else describe that.  Then hit the green "Propose Changes" button.

![image](https://github.com/user-attachments/assets/921350aa-789a-440e-b12a-f93eb5582967)

7. Github automatically takes you to a page to open a pull request.  If needed, you can add a description (often this is unnecessary for a typo fix, but since there was an issue related to this it is noted here). You can also choose a reviewer on the right.  Then hit the green "Create Pull Request" button.

![image](https://github.com/user-attachments/assets/7e84d815-e04b-4d8e-adc2-193aab8885be)

8. That's it! Now a maintainer will review and merge your fix into the book.  If they have questions or comments on your contribution, they will be left on the pull request and you should receive an email notification from Github.