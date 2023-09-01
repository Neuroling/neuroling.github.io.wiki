# Science Cloud settings
 
## 1 Linux VM with graphical environment
This approach uses the interface provided in the browser by the Science cloud. It has potential safety vulnerabilities as involves creating a user with a password so access would be possible without ssh key

### 1.1. Set up ssh key
See the 'Getting access to my VM' of the training material: https://docs.s3it.uzh.ch/cloud/training/training_handout/
It is likely you need to install Openssh feature for Windows(https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell#install-openssh-for-windows)
I had to install it copying the commands for powershell (up to the section connect to Open SSH server, excluding that) 

Once done go to power shell. In short: 
Go to windows `*powershell*`
- You will `ssh-keygen -t rsa -b 4096` to generate a key. Go with the defaults and it will save some files in your home directory .ssh
- From those files you will need to copy the public Key in the VM instance. So type  `cat ~/.ssh/id_rsa.pub` and copy the entire output. Go to the *Cloud dashboard* and paste it into the import KEY options of *Access and security*
- Then do `ssh -i ~/.ssh/id_rsa ubuntu@<your-instance-ip-address>` to access it. Get the IP from the cloud dashboard
- Next time you can just do `ssh ubuntu@<your-instance-ip-address>`

Now you are in the VM! 

Note: You can add several ssh keys to a VM

### 1.2. Updates and upgrades
> **IMPORTANT NOTE** 
It is the responsability the user to keep the VM up to date! some of the regular updates may be critical

- `sudo apt update` 
- `sudo apt upgrade`
- Critical updates will be regular. This process will have to be done regularly when working on the VM. It needs maintainance  constant `sudo unattended-upgrade`

### 1.3. Install Mate-minimal
- `sudo apt install tasksel`
- `sudo tasksel` 
- In the new menu select Mate-minimal (but leave the boxes with an asterisk as they are or you will uninstall things!!!!) 
- Use arrow keys and spacebar to select, press tab to go to the OK button)   

### 1.4. Create user 
 > **IMPORTANT SAFETY NOTE**  
- Install `sudo apt install fail2ban`to block it when someone puts the password wrong 3 times.
  
- Create user: `sudo adduser <yourusername>`
- Give a SECURE password! min 16 characters combination of letters, numbers and symbols...
- Ignore other details if you wish (press Enter in the upcoming queries
 

### 1.5. User Access to desktop environment
#### via Science cloud website
 - Simply click on the instance and in the *console* you will see the desktop environment window
#### via remote desktop 
 - In the VM linux console: `sudo apt install xrdp`
 - In the **science cloud dashboard**: go to *Access & security* and then to create a new group. It should have a 2 'egresss' fields. Then go to and *Manage rules* there you can create a custom TCP rule with the port 3389. Direction = ingress. Create the rule. The group should only have those two default egress rules and one ingress with 3389  
 - In the **science cloud dashboard**: go to your instance and *edit security groups* . Add the newly created group together with the default group into the VM groups
 - You will need to be in the machine with ssh (in windows power shell `ssh ubuntu@<instance ip>` 
 - Then you can open remote desktop and access the machine with: `<ip>:3389`

### 1.6. Attach a NAS
- `sudo apt install cifs-utils`
- If not created yet, create the directory `sudo mkdir /mnt/smbdir`
- Mount the NAS: `sudo mount -t cifs -o rw,user=<uzh_username>,uid=<user> //<nas_address> /mnt/smbdir` ( user will be your ubuntu user id)
e.g., `sudo mount -t cifs -o rw,user=gfraga,uid=pepitogrillo //idnas12.d.uzh.ch/XX$ /mnt/smbdir` 


### 1.7 Matlab  
- Open MATE Terminal 
- Type `matlab`
- Wait a bit. 
- Do some science

## 2 Working in the Linux Virtual Machine
With the right workflow the need for the VM graphical environment will be minimal

**IMPORTANT!**
You must keep the VM up to date. When initiating it, do: 
- Check and install updates `sudo apt update && sudo apt upgrade -y`
- Reboot the machine `sudo reboot` 



### Graphical environment limitations
We use this environment to have more user friendly access some toolboxes, script running and troubleshooting. 
**But** Keep in mind in the current setup the desktop environment:
- may **NOT** capable to render advanced plots
- is laggy
- the *user* created does not have *sudo* permissions

Command line from your local terminal `ssh ubuntu@<ip of your VM>` will be better for things like:

- Mount NAS storage
- Copy files to directories accessible to all possible users
- Installations and upgrades of the VM (as they are not linked to a user)

### Suggested workflow 
- Use a **central storage location** that will be accessible from both local and cloud VM
- Ensure you or your team have a **snapshot** of a VM with the main programs you need
- When possible **test your pipeline locally** in your machine (e.g., with a couple of subjects)
- You may download and install toolboxes (e.g., EEGlab) locally and then copy them to the cloud or, if possible (not all will work), have them from the start in the *central storage*
- Use **relative paths** in your scripts (e.g., use a function to obtain the current directory and set it as your 'base directory') and **avoid platform-specific delimiters**. Matlab example: `fullfile(myBaseDirectory,'Data','Raw')` and NOT `~~[myBaseDirectory,'\Data\Raw']~~`
 
 


# Jupyter book
Create a publication-quality book and documentation made from a bunch of markdown files
Documentation: https://jupyterbook.org/en/stable/intro.html 

## Basic workflow
We can create a book from a collection of markdown files with guidelines. 
See link: https://jupyterbook.org/en/stable/start/your-first-book.html

Basically we need to: 
- Install Jupyter-book in our Conda environment
- Create a folder with
 	* A configuration file (_config.yml)
	* A table of contents file (_toc.yml)
	* Your book’s content (e.g., .md files) 
- From our conda environment type: ````jupyter book build mybookname/````

## Troubles running Jupyter-book
Check if you type jupyter-book in your environment and you receive some errors instead of the jupyter book options. 
It seems there are some compatibility problems with latest Python versions. Then you can create an environment with python=3.7  for which Jupyter book seems to have been tested. `conda create mybook-env python=3.7` 

## Publish to github pages
- Clone our github repository (must be publi and we need to select the gh-pages branch in the repository settings/branch)
- Install ghp-import in our conda environment: ```` pip install ghp-import```` 
- Then in our local cloned repository we make changes in the book files, build the book:
```python 
jupyter book build mybookname
```
- In conda prompt we go to the folder containing the book and type:
```python
ghp-import -n -p -f _build/html
```
- Then we push the changes to the origin and it should become accessible in our github pages: *mygithubpagename.github.io/myBookRepo*

## Rendering mermaid diagrams in your book
The package 'mermaid' allows pretty flowcharts in md files that you can view in github. However the charts won't be displayed in the book unless you do:

* ```pip install sphinxcontrib-mermaid```

* In your .md file with the flow chart use curly brackets to specify mermaid. For example:  
   ```` 
	````{mermaid}
	stateDiagram-v2
       [*] --> Still
       Still --> [*]
       Still --> Moving
       Moving --> Still
       Moving --> Crash
       Crash --> [*]````
   ````
* In your book's _config.yml file include these lines:
```` 
sphinx:
  extra_extensions:
  - sphinxcontrib.mermaid
````

See: https://blog.ouseful.info/2021/11/02/previewing-sphinx-and-jupyter-book-rendered-mermaid-and-wavedrom-diagrams-in-vs-code/
For editing charts with live preview go to https://mermaid.live/ (you can copy then the code into your md file) 



