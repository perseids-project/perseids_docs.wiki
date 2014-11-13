Before we start our supported OSs are:

	Ubuntu 12.04
	... more?

# Service Installation System
Here's my take-away from today's meeting.

The best solution is one that documents our environment ( what's installed and where ),
and provides the shortest command path ( the shell's equivalent of a click path ) 
for installing and managing services.
When I say service I mean our code, 
a Github project basically ( sosol, arethusa, etc. ), not third-party.

We're not in complete agreement with what the ideal environment looks like,
but that's okay.
We can still make progress.
Here's some simple steps I suggest we take to get the process started.

## Step 1. Establish a shared standard interface for our services
A service is always tied to a directory, because we have to clone a repo somewhere.
We call this directory the service home or just **service~** if you like.
Example:

	/var/www/arethusa

**service~** should have scripts to perform the following tasks.
There can be additional tasks but these 5 should exist.
I'll call them the **BIG-5**

	install
	uninstall
	start
	stop
	help -- list all availabe tasks

They can be shell scripts...

	./install
	./uninstall
	./start
	./stop
	./help

rake tasks...

	rake install
	rake uninstall
	rake start
	rake stop
	rake uninstall
	rake -T or rake -t .. I forget

...grunt, npm, or something else.

They don't have to work flawlessly, 
but they should be complete enough where they become the authoritive source for the **BIG-5** tasks.
If other documentation needs to be consulted, or environment variables need to be tweaked that's okay.

The quickest way to write these scripts is to save your bash history after installation.

	history

Just remove any unnecessary commands and hide sensitive info like usernames and passwords.
[Here's an example](https://github.com/fbaumgardt/OpenGreekAndLatin/blob/master/install.sh).

In the project's README.md file document how to to run the **BIG 5**.
If I have to install grunt or rake or some other command that doesn't come prebuilt before I can run the **BIG-5** I have to document that too in a simple shell script called...

	setup.sh

Which might look something like...

	#!/bin/bash
	sudo apt-get install ruby
	sudo apt-get install gem
	gem install rake

Try to minimize the amount of arguments and environment variables that must be set to properly run the **BIG-5**.
Zero is best!

Adhering to this standard means if all I know is the host and directory where a service is installed 
I can still perform the most basic and crucial tasks without having to consult other documentation other than 
http://github.com/username/service/blob/master/README.md, and possibly the task script itself if it fails.
Maybe some Googling will have to happen, and that's okay, but we should strive for installation to be as simple as something like...

	ssh username@host
	git clone http://github.com/user/service /path/to/service
	cd /path/to/service
	./setup.sh
	cat README.md
		"ahhh shell scripts"
	./install.sh 
		or rake install 
		or grunt install
	./start.sh

If a task terminates with an error that's fine.
Reading the task source code to start troubleshooting may sometimes be inevitable.

If we have this foundation for all services
a centralized task-runner ( which I'll abbreviate it as **CenTaR** ), something like THOR or Vagrant, can be integrated pretty easily.
Our chosen **CenTaR** will probably be built using a scripting language that has a system()-like function which can run shell commands.
In which case mapping the existing **BIG-5** task commands to what's required by our chosen **CenTaR** should be easy.

## Step 2. The CenTaR
We're still undecided.  
Here are some candidates mentioned in the meeting.
I'll list them here as possible candidates for becoming our chosen **CenTaR**.

* THOR
* Vagrant
* Fab
* Jenkins
* Docker

If I'm misguided about what these things actually do please let me know.
I'm assuming they're all a way of remotely installing software on a host aka they're a **CenTaR**.

If we can workout what the differences are between these 
we'll be able to better discuss what fits us best as an organization.

I know personally I'm confused as to how they're all different.

### Host Service Map aka Service Dictionary aka Perseus Environment Configuration

[We have the start of this](https://docs.google.com/document/d/1WNYwpE52lON6UD06eaUdZAjJrdUbuICiQKKQCtFqaz0/edit#heading=h.qjfaujcgx7t9)
I think the list of third-party dependencies are best specified in a service's install task.
Paths to config files, SSL or non-ssl, and web-service dependencies should be documented in the service's project root documentation... less searching required.

Something more streamlined like this is all that's needed...

	all
		http://github.com/PerseusDL/baselib:/path/to/baselib/
		
	http://perseus.org
		http://github.com/PerseusDL/service1:/path/to/service1/
		http://github.com/PerseusDL/service2:/path/to/service2/
		http://github.com/PerseusDL/service3:/path/to/service3/
		
	http://sosol.perseus.org
		http://github.com/PerseusDL/service1:/path/to/service1/
		http://github.com/PerseusDL/service2:/path/to/service2/
		http://github.com/PerseusDL/service3:/path/to/service3/
	
	... etc.

I'm not advocating a particular system or file format here.
This is just an outline of the necessary information we would need to properly document our environment, 
and provide the necessary configuration for a working **CenTaR** and continuous build environment.

## How to test installers?
### Virtual Machines for install testing.
I don't think AWS instances are the best approach.
AWS micro instances are free but they have such little memory that 
installers run very slowly and sometimes not at all.

Having a shared AWS instance for this kind of testing doesn't seem really feasible.
It **will** get left on.. costing us money.
It's hard to communicate when it will be wiped clean ( because of scheduling conflicts, timezone differences ).

So I'm going to set-up a virtual machine running Ubuntu 12.04 on my laptop.
I'm running Mac OSX 10.9.5.
I'll document the install process for others to use.

### Shared dependencies
Some services have the same set of dependencies because they're built on the same application-stack.

	Java -- Tomcat -- MySQL
	Ruby -- Apache -- Rails -- MySQL

If we can group the commands to install common application-stack dependencies together we can reuse them.
This can certainly wait until after we have individual service install tasks written.
We'll know then if there is any dependency overlap.
If there is... then it's probably a good idea to extract them into a separate installer...
**DRY -- Don't repeat yourself** and all that.

## We need standards.
I'm not suggesting we stop what we are all doing to implement these standards on all existing services no matter how small, but just to implement them as we go.
We want to get to a point where we can take over responsibility for installing and maintaining each other's applications and services without days or weeks of struggle.
The more we can establish team standards the easier it will be to meaningfully collaborate, which is something that is very hard to do with everyone basically working remotely.

Thanks for reading!