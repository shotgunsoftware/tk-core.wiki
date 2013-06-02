# Introduction 

# Projects and Configurations

- Pipeline Configurations
- Project setup
- tank command, python path
- storage layout and multi storage

# Tank from Shotgun and the Shell

- browser plugin and java applet
- tank command
- launching applications
- shell engine screencast!


# Folder Structure and Template System

- Diagram: template / folder structure
- Folder Creation
- Template System

# The Tank Context

- screenshot of context

# Engines and Apps

- Engines, apps
- Picking environment


# Building Reusable Apps

- QT
- multi apps
- Integrating existing pipeline tools


# Publishing to Shotgun

- depedencies



# Technical Details

Tank is written in Python and is essentially a series of scripts that are installed on the client 
machine. Integrations may not be entirely written in Python, this depends on the application that 
we are integrating into (e.g. we use some small snippets of mel code in our 
Maya integration but the majority of it is Python). Target platforms are Windows, Linux and Macosx.

Most asset management systems have a database for storage of metadata. Tank does not have a 
database of its own, instead it uses the Shotgun database for storage and context management.

The Tank API is not trying to "run the show" and it is absolutely not an "all-or-nothing" deal. 
Instead, Tank sits on the side and tries to be a place where scripts and artists can go for 
advice and assistance. One common approach to asset management is to attempt to gain full 
control over the file system and data flows in a pipeline. By knowing about everything that 
is going on in the pipeline, a system can track the content creation and processing in a 
very precise fashion. However, this approach comes at a cost - taking full ownership often 
requires that any existing tools would need to be rewritten and it introduces a central 
point where all the data needs to flow through. While this is sometimes a great approach, 
Tank attempts something somewhat more modest. Tank does not attempt to take ownership of the 
data. Instead, Tank tries to understand the data and be a helper that sits on the side. Tank 
knows where things should go on disk, and it make it easy for artists and developers to collaborate
and to be organize throughout the production process. 
