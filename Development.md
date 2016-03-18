# Dev environment configuration

## Mac (w/Eclipse)
Cry. And be very sad.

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
