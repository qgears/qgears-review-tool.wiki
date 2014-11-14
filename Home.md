# QGears Review Tool Wiki

After reading README.md on what QGears Review Tool is, and having the installation successfully accomplished with the help of INSTALL.md, additional handcrafted configuration is necessary to use the tool. The following tutorial will help through creating the configuration files, resulting in a setup that allows reviewing a subset of the source code of the QGears Review tool itself.

Note that this document assumes a basic knowledge of Eclipse, SVN and Subversive from the reader. As the QGears Review Tool supports reviewing files only in SVN repositories, the SVN interface of GitHub will be used. 

# Preparing the demo environment

The content of the qgears-review-tool github repo repository will be replicated into local SVN repo in the example. Commits will land in there, without requiring to set up an SVN server for the example.

First, check out the revision 10 of the QGears Review Tool repo into a temporary location:

```
svn co https://github.com/qgears/qgears-review-tool/trunk@10 /tmp/qgears-review-tool-trunk-r10
```

Create a local SVN repository and import the source tree:

```
cd ~
mkdir qgears-svn-replica
cd qgears-svn-replica
svnadmin create qgears-review-tool
svn import /tmp/qgears-review-tool-trunk-r10 file:///home/$USER/qgears-svn-replica/qgears-review-tool/trunk -m "Initial import of QGears Review Tool for reviewing its source code"
```

Create an Eclipse workspace into which the projects from the trunk of the SVN repository are imported. Use an Eclipse installation, into which the QGears Review Tool is installed according to the INSTALL.md file found in the qgears-review-tool github repo. This will help to avoid syntax errors and dependency problems which would bother the tutorial.

# Configuration

TODO 