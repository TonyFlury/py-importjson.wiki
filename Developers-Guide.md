# Please Read Before editing the code
There are two sets of instructions - doing a Development Change, and doing a Master merge. All changes are Development changes, unless there is a specific Issue raised to merge the change.

We distinguish between the two different change types to provide an extra layer of control as to when changes make the master and get published to places like pypi. As a general rule, only mile-stoned versions of the master will be published to pypi. 

Useful command to use during development are documented on the [Tools](https://github.com/TonyFlury/py-importjson/wiki/Tools) page.

## 1 Development Change

### 1 Before the change
* If there isn't an issue already, please create one so there is a record of what you are expecting to develop/fix
* Fork the master branch only - don't fork a particular branch unless absolutely neccessary.
* Make a local branch based on master - suggested naming - "Issue \<number\> - \<summary\>"
* Mark the specific issue as assigned to you.

### 2 During editing
* Make sure you edit changelog.py with a line describing your change, including the issue number - add it to the section for the next future release.
* Don't edit version.py unless you are planning to do a specific merge of your changes into the master for the next release.
* Make sure you add changes into the testscript(s) - current test_importjson.py
* Make sure that the coverage of your code with your new tests is > 98%; In the code add comments to any line not covered.
* If your code change adds a new feature to the JSON format, consider adding something to the examples directory
* Update the README.rst with any relevant documentation. Test the formatting with restview.

### 3 Releasing your change
* Commit and push your development branch to repository - don't merge back to master. Please ensure that your remote branch follows the naming convention : "Issue \<number\> - \<summary\>"
* On the Issue - add a "Fixed on branch" label to the issue, and add a comment to the Issue which states the name of the branch.

## 1 Master Merge

### 1 Before the Change
* Raise an Issue proposing a master merge - and be certain that you specify all the Issue numbers that you intend to merge.
* Mark each Issue to be merged with a "To be Merged" label and a milestone marker for the proposed release.

### 2 During the Edit
* Ensure your local master is up to date with remote master (i.e. the published code).
* Fetch each remote branch listed in the Issue and and merge in turn.
* As neccessary, create a new milestone on GitHub issues, and add milestone to all issues due to be merged.
* Resolve conflicts etc as you go - and re-run all tests after each merge - confirm coverage measures.
* Do a local commit after each successful merge
* If you can't get a particular change to merge successfully then make a note of the relevant issue which can't be merged.

### 3 After all the merges
* Edit version.py with new version number - and confirm that any version dependent tests still work.
* Commit and push new master 
* On GitHub:
    * Create a new release - Make sure all the changes which have been merged - include issue numbers and summaries
    * Mark all merged development branches as closed
    * Mark all merged issues as solved
    * use sdist to create a new distribution
    * use twine to push this new distribution to pypi
    * Check documentation on pypi
* Mark all the issues which have been merged as closed.
* On the Issues for which the merge failed; Add the "Help needed" Label on the issue, and add a comment stating the problems.