### Step 1: load apptainer from The Alliance cluster
`module load apptainer/1.1.5`

### Step 2: build a sandbox from github. Here, we use ubuntu as an example
`apptainer build --sandbox --fakeroot ubuntu.sandbox docker://ubuntu`

### Step 2 (optional): you can also convert your previous apptainer/singularity container image file (.sif) into a sandbox
`apptainer build --sandbox --fakeroot your_container.sandbox your_container.sif`

### Step 3: shell into the sandbox in editing mode with fakeroot
`apptainer shell --writable --sandbox ubuntu.sandbox`

### Step 4: install any program you like with apt-get install or apt install. For example, you can upgrade apt-get and use it to install vim as below:
`apt-get update`
`apt-get upgrade`
`apt-get install vim`

### Step 4 (optional): you may also install conda inside the container but please avoid installing it in $HOME as the $HOME directory is mounted as the home `directory in the cluster by default.`
`mkdir /myconda && cd /myconda`
`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
`bash Miniconda3-latest-Linux-x86_64.sh   # then follow the instruction to install it in /myconda directory`

### Step 5: exit the sandbox and convert it to the image file.
`exit`
`apptainer build ubuntu.sif ubuntu.sandbox`

### Step 6: run program in the cluster (either in an interactive node or in a batch job)
`module load apptainer/1.1.5     # include this in your batch job script`
`apptainer exec /path/to/ubuntu.sif /path/to/<binary.excutable> <options>     # change <binary.excutable> to the program you installed. If the directory is not in $PATH, you may include the full path in front.`

