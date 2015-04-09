# Reviewing in the Eclipse UI

For convenience, a perspective is defined called **Q-gears review tool**. This part of the tutorial assumes this perspective to be selected.

## Prerequisites
* an Eclipse workspace installed and reviewed
* the review tool installed and configured
* an Eclipse running with the '**Q-Gears review tool**' perspective open
 * first time, an error message will pop up because no personal review  configuration file has been specified

## Reviewing a file
* Open a source set in the '**Review tool main view**'!
* Double-click on a class to be reviewed to open it in the editor
* Review the file
* After reviewing, right-click on the file, still in the '**Review tool main view**'
 * in the popup menu select '**Create new review entry**'
* In the window titled '**New review for ...**', select the **Annotation type** according to the contents of README.md file in this repo
* In case selecting **reviewTodo** or **reviewOff**, it is strongly recommended to leave a comment
* mark the invalidated reviews, if any
* Save the review
 * Press '**Finish**' if you want to save the review on behalf of your user
 * If you want to save the review on behalf of someone else, click the '**Next**' button
  * edit the '**User**' field, then click '**Finish**'

* Repeat the above process for all the files in the review tool main view
 * the '**Review source set todo list**' view helps to summarize the files you still have to review