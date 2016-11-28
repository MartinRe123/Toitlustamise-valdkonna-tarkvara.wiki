If your project was reviewed during a peer review, then analyze the review and post a response to the review in your wiki. The deadline is along with the 4th iteration deadline. Note that you will also get points from responding to the review, so even if you did not find time to create a review yourself you can still be awarded with bonus points from the response.

###Code review

* _The code was also partly commented. There were not many comments, some files had more comments than others, but those that were there were mostly appropriate and helped understand the code / purpose better. There were a few comments that seemed to be forgotten there, such as: “//ülearune rida??”_
   * **Response:** We agree that in our code are not much comments, because the amount of code is very big and to comment everything is big work itself. And of course there you can found some forgotten comments, but that is not a problem to our code effictiveness.
* _A few minor notes we made during the review were: 1) Menu.php file had empty php tags for no reason 2)The filenames don’t really follow the conventional naming (Capital letters) 3)Under translations for EN the word Atleast is misspelled – should be At least_
   * **Response:** Some details we have not paid our attention, but to make our code more beautiful and official, we correct these minor mistakes. 

###Installation test

* _A minor improvement in the guide itself might be to include the configuration files that need to be edited in case the ports used by XAMPP by default are taken, but then again most users would be aware of this or could get the information from the internet if needed._
   * **Response:** Good point, we add the improvement about ports to our quide.

###Acceptance test

* _Issue 1 – Long names make the page impossible to log out of
Based on available data – No field requirements in the documentation, but 100 varchars in database – attempted to add a department with 105 characters in it.
Expected result: An error message from front end or an ORA error. Actual result: The excessive 5 characters were smartly removed from the end of the string before database insert. However, when I logged in with the user, I was stuck and unable to log out as the title pushed the layout off the screen._
   * **Response:** We are aware of the issue. It's a minor CSS fix for us.
* _Issue 2 – User is allowed to change their password to anything (including leaving it empty) In such cases logging in works with an empty password and the bug mentioned under FR2 occurs._
   * **Response:** It's important bug we haven't noticed. Created issue to fix the bug.
* _Issue 3 – The “Uus parool” and “Korda uut parooli” fields don’t have to match for the password to be changed_
   * **Response:** Like previous issue, added new issue to issue tracker.
* _Issue 4 - Language can be changed, the buttons are present, but the translations are missing for several pages in the EN and RU languages. (Issue was already documented in the wiki.) * Issue 5 - The page exists, but contains none of the info specified in the functional requirements. (Issue already documented in the wiki) * Issue 6 – Dates in the past as well as invalid dates can currently be added, but the issue is already documented in the wiki._
   * **Response:** Thanks for noticing.
* _Issue 7 – If any of the fields contain ‘;’ separator for the ingredients, then a PHP error occurs and is visible every time the menu is opened._
   * **Response:** We add this to help page for user, to remind him/her that ';' is not allowed to use.

