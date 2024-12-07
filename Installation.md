# Installation

## Build the virtual machine

To install and run RAGIT locally the easiest way is to use a virtual machine
that can be created using [vagrant](https://developer.hashicorp.com/vagrant/install#darwin).
You will need to have vagrant installed on your machine . Assuming you already
have vagrant installed then you need to follow these steps to install the
repository under your home directory (you can always install it in any other
directory if needed).

```
cd ~
git clone git@github.com:adaptaware/ragit.git
mkdir ~/ragit-data
cd ragit
vagrant up
vagrant ssh
```

Now you can ssh to the newly created virtual machine which should be ready
to go.

## Create the dummy collection

The dummy collection is been used for testing purposes. The files to copy there are part of the repo:


## Create the settings file.

Under your vagrant's machine home directory `/home/vagrant` create a new file
called `settings.json` and store into it a valid OpenAI key in the following
format:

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


