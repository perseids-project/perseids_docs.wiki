The best solution is one that documents our environment to a useful level,
and provides the shortest command path ( the shell's equivalent of a click path ) to installing and managing services...

## Service to install other services -- "The initial infection."
Ideally this shouldn't require anything that doesn't come equipped with out base installation.
SSH and a Shell?

	scp to host
	ssh to host
	./install

## Service host map -- "What disease infects who exactly where?"
Where do we store the authoritative copy?  Publicly on Github ( security concerns)?

	all
		service1:install/dir
		service2:install/dir
		
	host1
		service1:install/dir
		service2:install/dir
		service3:install/dir
		
	host2
		service1:install/dir
		service2:install/dir
		service3:install/dir

## Installing a service
Probably take on this form...

	git clone [proj]
	gem install [gem]

## Establish a standard interface
Map your methods with a standard interface.
The necessary commands...

	install
	start
	stop
	tasks, help 	<< List available commands.
	type			<< "rake, grunt, etc."

## Developing installers
AWS Host shared -- Communicate with each other
Virtual host on machine -- We should establish standard OS and shared libraries