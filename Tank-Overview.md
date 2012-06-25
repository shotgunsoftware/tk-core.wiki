What is the Tank Platform? In summary, one could say that *Tank is an asset management extension to Shotgun*. However, in reality, this is probably a description that is a bit too simplistic. Tank is really a couple of 
fundamentally different things. Here are the highlights:

* Tank helps artists find, organise and share their data.
* Tank is a software platform that makes it easy to write and share pipeline tools.
* Tank connects Shotgun and the file system.
* Tank makes it quick to start up a new Project.

In the following sections, this document tries to give a more detailed overview of
the main high level features of Tank. What is it? How does it differ from other 
asset management sytems? And most importantly, what value can it add to your studio?


# Tank Platform Basics

## The Tank philosophy

The Tank API is not trying to 
"run the show" and it is absolutely not an "all-or-nothing" deal. Instead, Tank sits
on the side and tries to be a place where scripts and artists can go for advice and assistance. 

One common approach to asset management is to attempt to gain full
control over the file system and data flows in a pipeline. By knowing about
everything that is going on in the pipeline, a system can track the content creation and processing
in a very precise fashion. However, this approach comes at a cost - taking full ownership 
often requires that 
the tool chain needs to be rewritten and it introduces a central point where all the data needs
to flow through.

While this is sometimes a great approach, Tank attempts something somewhat more modest. **Tank does not 
attempt to take ownership of the data**. Instead, Tank tries to understand the data and be a helper that
sits on the side and can be used by scripts as a convenience. Tank knows where things should go, 
Tank knows how to work with the data, communicate with teams etc. 

## It's a *Platform*

* modules, apps, engines
* install upgrade
* project configuratoin, management
* our code vs your code vs other people's code. All works together
* integrate your old stuff
* or just let your old stuff b where it is
* gradual adoption

## Multiple solutions

* There are many ways to solve the same problem


## Configuration

* Clone project
* Configuration holds the "glue" between the apps
* Share an "ingest" environent for complex multi studio projects

## The social pipeline
* notes at checkin
* message when someone else works on your scene
* tracking your context - tank knows what a file is attached to
* 


## Extends shotgun into the File System

## Extends the file system into the Cloud


# Tank Features

## Apps and Engines

* github, tank app store etc.
* different versions for different projects

## Environments

* per department

## Template System

* paths 
* inputs and outputs


# Extending Tank

* converting existing apps
* forking
* designed for collaboration
* reuse between projects / fork from project to project
* 



# Technical Details


## Code and Database

Tank is written in Python and is essentially a series of scripts that are installed on the
client machine. Integrations may not be entirely written in Python, this depends on the 
application that we are integrating into (e.g. we use some small snippets of `mel` code 
in our Maya integration but the majority of it is Python). Target platforms are Windows, Linux
and Macosx.

Most asset management systems have a database for storage of metadata. Tank does not have a 
database of its own, instead it uses the Shotgun database for storage and context management.





