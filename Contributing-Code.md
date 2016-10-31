### Contributing to a project

When contributing to a project you must propose a pull request for each modifications you do.
To do a PR, please follow this instructions :

```bash
git checkout master #make sure your base is the master
git checkout -b nameOfYourNewBranch #create a new branch and start to work locally on this branch
  
... #do your change
  
git add yourFile* #add the files to the commit
git commit #create a beautiful messages for the commit, please follow the guideline below
git push origin nameOfYourNewBranch #push the branch on the remote origin
```

Then we advise to create your PR from the github website, make sure to read your changes again.
More documentation here : https://git-scm.com/documentation

### Commit Messages

The style and format of your commit messages are very important to the health of the project. A good commit message helps not only users reading the release notes, but also your fellow Aporeto developers as they review git log or git blame to figure out what you were doing.

Commit messages should be in the following format:

``` 
#comments
<type>: <summary>
<body>
<footer>
<transition-state >
```
  
### Types

* Allowed type values are:
* New — A new feature has been implemented
* Fixed — A bug has been fixed
* Docs — Documentation has been added or tweaked
* Formatting — Code has been reformatted to conform to style guidelines
* Test — Test cases have been added
* Task — A build task has been added or updated

### Message summary

The summary is one of the most important parts of the commit message, because that is what we see when scanning through a list of commits, and it is also what we use to generate change logs.
The summary should be a concise description of the commit, preferably 72 characters or less (so we can see the entire description in github), beginning with a lowercase letter and with a terminating period. It should describe only the core issue addressed by the commit. If you find that the summary needs to be very long, your commit is probably too big! Smaller commits are better.

For a New commit, the summary should answer the question, “What is new and where?” For a Fixed commit, the summary should answer the question, “What was fixed?”, for example “Wrong Python version in Kafka Dockerfile”. It should not answer the question, “What was done to fix it?” That belongs in the body.

Do not simply reference another issue or pull request by number in the summary. First of all, we want to know what was actually changed and why, which may not be fully explained in the referenced issue. Second, github will not create a link to the referenced issue in the commit summary.

### Message body

The details of the commit go in the body. Specifically, the body should include the motivation for the change for New, Fixed and Task types. For Fixed commits, you should also contrast behavior before the commit with behavior after the commit.
If the summary can completely express everything, there is no need for a message body.

### Message footer

If the commit closes an issue by fixing the bug, implementing a feature, or rendering it obsolete, or if it references an issue without closing it, that should be indicated in the message footer.
Issues closed by a commit should be listed on a separate line in the footer with an appropriate prefix:
"Fixes" for Fixed commit types
"Closes" for all other commit types
For example:

```
Fixes #1234
```

or in the case of multiple issues, like this:

```
Fixes AD-1234, AD-2345
```

Issues that a commit references without closing them should be listed on a separate line in the footer with the prefix "Refs", like this:

```
Refs #1234
```

or in the case of multiple issues, like this:

```
Refs #1234, #2345
```

If a commit changes the API or behavior in such a way that existing code may break, a description of the change, what might break, and how existing code should be modified must be noted in the footer like this:

```
BREAKING CHANGE:
Dockerfile of Kafka has been changed, you must generate a new image of Kafka.
```

### Examples

```
Fixed: Wrong Python version in Kafka Dockerfile
 
Previously, the Kafka's Dockerfile installed the version 3.0 of Python. This version of Python 
did not work with the lib configobj.
 
We now make sure to install the version 2.7 of Python by specifying the version when installing
Python.
  
Fixes AD-1234
```