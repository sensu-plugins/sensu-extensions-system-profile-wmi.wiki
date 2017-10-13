Here are my notes from manually installing dependencies and building a gem artifact for this extension.

This gist was helpful to me in figuring out how Ruby Devkit works with the Ruby environment installed by choco:  [Full Ruby Stack Install using Chocolatey and PowerShell · GitHub](https://gist.github.com/ferventcoder/947479688d930e28d632)

The base system is a VM built from [this Vagrant base box](https://app.vagrantup.com/mwrock/boxes/Windows2012R2)

## Install build dependencies

1. [Install chocolatey package manager](https://chocolatey.org/docs/installation)
2. In elevated cmd prompt (run as administrator)
	1. `choco install git` so we can check out the repo (installs msys2 etc)
	2. `choco install ruby` to get Ruby 2.4.2.2 in `C:\tools\ruby24`
	3. `choco install ruby2.devkit` to get Ruby Devkit 2.0+ in `c:\tools\DevKit2`
3. Install atom or another editor so we can properly edit text files 🙃 
4. Use editor to add  `C:\tools\ruby24` to list of rubies in `C:\tools\DevKit2\config.yml`
5. In elevated powershell (run as administrator)
	1. change directories to `C:\tools\DevKit2`
	2. `$env:PATH +=';c:\tools\ruby24\bin;'` (ensures ruby and gem executables are in our path)
	3. run `ruby .\dk.rb install -f` to install ruby devkit into ruby24 environment
6. git checkout the extension project, change working directory to the cloned repo
7. Install our gem deps
	1. `gem install bundler`
	2. `bundle install`

## Build the gem
1. `bundle exec rake build`
2. [Download](https://sensuapp.org/downloads) and install Sensu so we can test the gem build
3. Install extension and configure sensu
	1. `C:\opt\sensu\embedded\bin\gem install pkg/sensu-extensions-system-profile-wmi-0.0.1.gem`
	2. Create sensu config to ensure extension is loaded and can connect to a transport
4. In elevated cmd prompt, add service for sensu-client
	1. `sc create sensu-client start= delayed-auto binPath= c:\opt\sensu\bin\sensu-client.exe DisplayName= "Sensu Client"`
5. Start sensu client service, validate that metrics are being sent to transport