# Installation

### Build the virtual machine

Currently, the installation requires 
[vagrant](https://developer.hashicorp.com/vagrant/install#darwin)
and virtual box thus mac M3 users
will not be able to install it using this approach. In the case of the mac M3
you can try either using virtual environment of just installing it natively;
either way we will shortly have more details instructions about how to do this.

To install and run RAGIT locally the easiest way is to use a virtual machine
that can be created using vagrant. You will need to have vagrant installed
on your machine . Assuming you already have vagrant installed then you need to
follow these steps to install the repository under your home directory (you
can always install it in any other directory if needed).

```
cd ~
git clone git@github.com:codingismycraft/ragit.git
mkdir ~/ragit-data
cd ragit
vagrant up
vagrant ssh
```

Now you can ssh to the newly created virtual machine which should be ready
to go.

### Store a valid OpenAI API key

Under your home directory `/home/vagrant` create a new file called
`settings.json` and store into it a valid OpenAI key in the following format:

```json
{
    "OPENAI_API_KEY": "<valid-open-ai-key>",
    "VECTOR_DB_PROVIDER": "CHROMA"
}
```

**Run the tests**
```
cd /vagrant/ragit/
pt
```

# MS Windows specific instructions
On a fresh windows 11 installation the steps to install ragit are the following:

## Install git 

From the following link you can download git for windows:
```
https://git-scm.com/download/win
```

double click on the downloaded file and continue installing using the defaults.

## Start the Git Bash Command line

Once the installation is done start the git bash command line:

![image](https://github.com/user-attachments/assets/4d91a501-b73b-4ff5-9422-fd960271c828)

At this point you should have a command line similar to the following:
![image](https://github.com/user-attachments/assets/79554a1f-5f5f-44ec-8546-3901afc89b6c)
##  Handle automatic EOL conversion in git

```
 git config --global core.autocrlf false
```

## Clone the Ragit Repo
In the above command line you can clone the ragit repo by following these steps:

```
$ mkdir ~/repos
$ cd ~/repos
$ git clone https://github.com/codingismycraft/ragit.git
```

## Install VirtualBox

VirtualBox is one of the Hypervisors that are supported for Vagrant on Windows; from the following
link:

```
https://www.virtualbox.org/wiki/Download_Old_Builds_7_0
```
Note that we are not installing the latest version (which as of now 7.1) but the 7.0
![image](https://github.com/user-attachments/assets/d1fc316b-e0eb-4f13-b140-244c61dea5b5)

After the installation you should able to start the virtualbox.

## Install Vagrant

Download it from here:  

```
https://developer.hashicorp.com/vagrant/install?ajs_aid=cd355899-2e40-4d29-8467-5a9b1ac14f82&product_intent=vagrant
```

## Run vagrant
From Git Bash command line execute the following:
```
mkdir ~/ragit-data
cd ~/repos/ragit/
vagrant up
```

Building the machine for the first time will take a while, so wait until the above process finishes.

## Run Ragit

Now you are ready to run the ragit application.  SSH to the VM by running the following:

```
vagrant ssh
cd /vagrant
pip3 install -r requirements.txt
cd
```
At this point you should be in the home directory of your VM. When you are there you must a file named `settings.json`

```
vim settings.json
```
add the following content to it:
```
{
    "OPENAI_API_KEY":  "valid-api-key",
    "VECTOR_DB_PROVIDER": "CHROMA"
}
```
and save and close the file.

```
cd /vagrant/ragit
pt
```
This should run all the unit tests for ragit and running them successfully 
is a sign that the application is ready to use.

The expected output should be similar to the following:
![image](https://github.com/user-attachments/assets/99d86b5c-74b7-4f3d-8e26-0dc90ee217e0)



