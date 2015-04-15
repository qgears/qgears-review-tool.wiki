# Supported workflow

The goal of a review is to reach a state of a *file set* in which all files are reviewed. 

All the reviewers have to iterate all over all files in the *file set*, review them and set the state of files to either of the ones below:
 * **OK**, if the reviewer approves the file as is, judging that no modification is required
 * **TODO**, if the reviewer finds that the file cannot be approved as is, and need modification - in this case, adding textual reasoning is strongly advised
 * **OFF**, if the reviewer recommends that the specific file should not be the part of the file set 

Note that a review and the state setting belongs to the specific SCM revision of the reviewed file present in the reviewers' workspace.

After a file is marked with the **TODO** state, it either...
* has to be corrected
* or a reviewer must mark the last review as invalid if it is reasonable

As modification are made and contents of a file changes, its SCM revision is incremented or changed: as a consequence, all **OK** reviews for that file become obsolete and the state of the file changes to **OLD**.

If a file is either in **OLD** or **TODO** state it has to be reviewed again.

The following state chart summarizes the most frequent state transitions of a file, from the aspect of reviewing:

![States of a file from the aspect of reviewing](images/hu.qgears.review.filestates.png)

# Reviewing in the Eclipse UI

For convenience, a perspective is defined called **Q-gears review tool**. This part of the tutorial assumes this perspective to be selected.

## Prerequisites
* an Eclipse workspace installed and reviewed
* the review tool installed and configured
* an Eclipse running with the '**Q-Gears review tool**' perspective open
 * first time, an error message will pop up because no personal review  configuration file has been specified

# Reviewing a file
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