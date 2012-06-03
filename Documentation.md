Welcome to Tank! This is the new documentation and it is a **WORK IN PROGRESS**

These are the main sections of the new documentation. Each section is a longer "document".


* [[Tank Overview]] - how tank works

* [[Installing and Upgrading Tank]]

* [[Configuring Tank]]

* [[Developing Tank Apps]] 










----------------------------------------
old documentation below:

This section of the documentation contains both reference material, suitable for users who 
already knows a bit about Tank, and introductory material, explaining some of the base technical
concepts of Tank. If you are new to Tank, we recommend that you start with the Technical overview
section further down in this document.


# Reference Documentation

For information and details, see the following sections:

### API and Development
* For a information on how to **resolve and create paths on disk**, [click here](core_api).
* For a information on how to **launch engines and manage the context**, [click here](launch_engine).
* For information on how to **develop your own apps**, [click here](developing_apps).

### Installation and Configuration 
* For information about **how to install Tank**, [click here](installing.html).
* For information **how to configure Tank**, [click here](configuring.html).

### Upgrading your version of Tank

This is what you need to do:
* Have a Tank installation that you want to upgrade with new versions of the code? 
  [Read here](upgrading.html).


# Technical Overview

In this part of the documentation 
we cover how Tank works, how Tank can be used in your pipeline and how to 
maintain and configure Tank. The primary audience for this documentation are Pipeline developers 
and TDs. 

What is Tank? In summary, one could say that *Tank is an asset management extension to Shotgun*. However,
in reality, this is probably a description that is a bit too simplistic. Tank is really a couple of 
fundamentally different things. A more detailed summary of what Tank is would include a couple
of different areas:


* Tank helps artists find, organise and share their data.
* Tank is a software platform that makes it easy to write pipeline tools and extensions.
* Tank is a file system centric front-end to Shotgun.

## Technical details

Tank is written in Python and is essentially a series of scripts that are installed on the
client machine. Integrations may not be entirely written in Python, this depends on the 
application that we are integrating into (e.g. we use some small snippets of `mel` code 
in our Maya integration but the majority of it is Python). Target platforms are Windows, Linux
and Macosx.

Most asset management systems have a database for storage of metadata. Tank does not have a 
database of its own, instead it uses the Shotgun database for storage and context management.


## Brief Design Overview

Tank is modular. In fact, Tank is a collection of relatively independent components held together
by a thin foundation framework. Each application that Tank supports has an *Engine*. The engine 
integrates tank into the host application and makes it easy for individual pieces of functionality 
to integrate into the host application. The engine also typically has a menu or shelf where these 
individual pieces of functionality can put various commands and actions. We call such an individual
piece of functionality an *App*:

1. 
<center>
![Apps](images/intro_apps.png) 
</center>

In addition to this, Tank has a very light weight API which handles resolution of file paths on disk
to a list of all relevant locations in the pipeline. In order to do this, Tank keeps a configuration 
file **per project** which holds all the relevant locations in the pipeline. Each of these is a 
name-value pair, where the value is a pattern containing wild card entries such as `%(Shot)s` or 
`%(Name)s`. This file provides a central place for all key locations that Tank needs to know about.

<center>
![API](images/intro_api.png) 
</center>

Finally, Tank needs to configure the settings which are available for each App and Engine.
Typically the options which can be configured relate to where files are stored on disk.
Therefore, multiple configurations are typically needed for a single project. You may 
want to store asset files in a particular way and Shot files in a different way. In addition to 
this, you probably want to use a slightly different set of apps. Or perhaps you want to split
it up so that different departments use different tools. Each engine and collection of apps 
is configured using a simple config file. We call this an **environment**. 

<center>
![Overview](images/intro_envs.png) 
</center>

When the engine starts up (typically at the same time as the host application itself starts up), 
it will try to figure out which environment to use. This process is configurable.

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


