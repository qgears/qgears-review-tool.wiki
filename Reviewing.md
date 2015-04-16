# Supported workflow

The goal of a review process is to reach a state of a *file set* in which all files are reviewed. Acceptance criteria of reviewing is up to the user, but the default is that all files have to be reviewed and approved by at least two reviewers.

A state is associated to all the files from the aspect of review; one of the ones defined in [ReviewStatus.java](../blob/master/hu.qgears.review/src/hu/qgears/review/report/ReviewStatus.java). Initially, the state of all files is **MISSING**, meaning no one has reviewed them.

All the reviewers have to iterate all over all files in the *file set*, review them and set the state of files to either of the ones below:
 * **OK**, if the reviewer approves the file as is, judging that no modification is required
 * **TODO**, if the reviewer finds that the file cannot be approved as is, and need modification - in this case, adding textual reasoning is strongly advised
 * **OFF**, if the reviewer recommends that the specific file should not be the part of the file set 

Note that a review and the state setting belongs to the specific SCM revision of the reviewed file present in the reviewers' workspace.

After a file is marked with the **TODO** state, it either...
* has to be corrected
* or a reviewer must mark the last review as invalid if it is reasonable

As modifications are made and the contents of a file changes during the review process, its SCM revision is incremented or changed: as a consequence, all **OK** reviews for that file become obsolete and the state of the file changes to **OLD**. 

If a file is either in **OLD** or **TODO** state it has to be reviewed again.

The following state chart summarizes the most frequent state transitions of a file, from the aspect of reviewing:

![States of a file from the aspect of reviewing](images/hu.qgears.review.filestates.png)

A review for a file set is considered to be done if all the files are in **OK_MORE_REVIEWERS**.

# Reviewing in the Eclipse UI

The workflow described above is supported by an Eclipse UI.

For convenience, a perspective is defined called **Q-gears review tool**. This part of the tutorial assumes this perspective to be selected.

## Prerequisites
* an Eclipse workspace installed and reviewed
* the review tool installed and configured
* an Eclipse running with the '**Q-Gears review tool**' perspective open
 * first time, an error message will pop up because no personal review  configuration file has been specified

## Reviewing a file
1. Open a source set in the '**Review tool main view**'!
1. Double-click on a class to be reviewed to open it in the editor
1. Review the file
1. After reviewing, right-click on the file, still in the '**Review tool main view**'
  in the popup menu select '**Create new review entry**'
1. In the window titled '**New review for ...**', select the **Annotation type** according to the contents of README.md file in this repo
1. In case selecting **reviewTodo** or **reviewOff**, it is strongly recommended to leave a comment
1. mark the invalidated reviews, if any
1. Save the review
 * Press '**Finish**' if you want to save the review on behalf of your user
 * If you want to save the review on behalf of someone else, click the '**Next**' button
  * edit the '**User**' field, then click '**Finish**'

* Repeat the above process for all the files in the review tool main view
 * the '**Review source set todo list**' view helps to summarize the files you still have to review
* after reviewing a subset of files from the reviewed *file set*, commit your reviews

## Statistics

The Review Tool allows the reviewers to **keep track on the review process** both from a process-specific and a personal aspect.

### Personal statistics

* the '**Review source set todo list**' view provides on the personal progress, listing the files that need to be reviewed personally

### File set statistics

* as collaboration of reviewers is managed via the SCM, always update your workspace, including your review folder to view the most recent state of review process
* the '**Review source set statistics view**' provides an overall view on the progress of the review process, showing the state of all the files in the defined set

### Exporting statistics

HTML-format statistics can be exported, with contents mostly identical to that of the '**Review source set statistics**' view.
1. right click on the source set in the '**Review tool main view**' -> select the menu item titled '**Export review statistics as HTML**'
1. enter the settings the the export dialogs then click '**Finish**'