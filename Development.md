# Dev environment configuration

The default project settings use MySQL as the database type. Please ensure you have a local install of a recent MySQL database server, and have created a local database 'platify' (with a privileged user 'platify', password 'platify').

## Eclipse
1. Download and extract grails-2.3.11
2. Download and extract Eclipse Luna from eclipse.org (at the time of writing, Mars.2 is the latest Eclipse version, but the GGTS plugin doesn't work with that version. Use Luna instead.).
3. Download and extract tc server (so you can debug in realtime): https://network.pivotal.io/products/pivotal-tcserver
4. Drag the GGTS plugin (the install button) from the eclipse marketplace onto your workbench (https://marketplace.eclipse.org/content/groovygrails-tool-suite-ggts-eclipse).

Once you have the GGTS plugin running, you can point your settings to the correct version of grails (under eclipse preferences->groovy->grails) and create a server instance using the tc server directory you extracted in step 3. When creating the tc server, you will be prompted to select a template. I suggest 'base'.

Then you can create a new eclipse grails project, and point it to the platify git repository as its external location. 

## Mac (w/IntelliJ)
(pre-req: install homebrew)

1. Install SDKMan: `curl -s get.sdkman.io | bash`
2. Install Grails 2.3.11: `sdk install grails 2.3.11`
3. Install mysql: `brew install mysql`
4. Install IntelliJ: `brew cask install intellij-idea`
5. Clone this repo.
6. Run IntelliJ and open this existing folder.
7. When running IntelliJ, point to grails installation folder (inside SDKman folder)

## Windows 10 (w/IntelliJ)
* Install 1.8 java version "1.8.0_31"
* Install Grails-2.3.11
* Install IntelliJ IDEA Ultimate 15.0.4: 1) Apply for an educational full license using your harvard email: https://www.jetbrains.com/student, 2) Register license and activate product
* Install MySQL: 1)Create user:platify password:platify, give him DBA rights, 2) Create platify schema
* Clone or pull github platify repo
* Create a new project from existing sources: 1) project directory: select local git repository, 2) project SDK: select java sdk 1.8.0_31 home, 3) Use library: select the location of Grails 2.3.11 installation
* Start debugging
