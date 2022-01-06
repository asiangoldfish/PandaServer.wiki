This guide will also apply to Debian-based systems like Ubuntu.

Install the following packages: curl, git, python3, python3-pip, python3-venv
```
sudo apt update
sudo apt install curl git python3 python3-venv -y
```

Clone the repository
```
git clone https://github.com/asiangoldfish/PandaServer.git
cd PandaServer/
```
To enable live reload, Panda Server depends on Nodemon, which is a NodeJS application. Panda-manager by default requires Nodemon globally installed, however the script can be tweaked to support Nodemon locally installed in the project directory.

- Install NodeJS
```
sudo apt install node -y
```

- To globally install Nodemon:
```
   npm -i -g nodemon
```

- Locally install Nodemon:
   ```   
   npm install
   ```

   Use your text editor of choice and in *panda-manager*, search for a line that says:
   ```
   nodemon server.py ${port}
   ```

   Change this line to the following:
   ```
   npx nodemon server.py ${port}
   ```

In order to use panda-manager, the command must be prefixed with "bash", i.e `bash panda-manager`. To use the command without the prefix, add it to PATH. Environment variables may reside in different locations. This guideline suggests .bash_alias, although other files like .bashrc can be used

- Create a file named .bash_alias in your home directory if does not already exist
- Use your text editor of choice and add the following lines at the end of the file (replace */project/dir/* with the full path to the project directory):
   ```
   # Panda server's manage utility
   PATH=$PATH:/project/dir/
   ```

   Thereafter, either source the file.
   ```
   source ~/.bash_alias
   ```

panda-manager can now be fully utilized! Use it to install dependencies. When prompted, enter Y.
```
panda-manager --download modules
```

Use panda-manager to launch the server
```
panda-manager --start
```

To customize the server settings, you can change values in the configuration file *settings.ini*. Click [here](./configurations.md) to read the documentation for this file. To read the documentation for panda-manager, click [here](./commands.md)
sudo apt install curl git python3 python3-venv -y
Clone the repository

git clone https://github.com/asiangoldfish/PandaServer.git
cd PandaServer/
To enable live reload, Panda Server depends on Nodemon, which is a NodeJS application. Panda-manager by default requires Nodemon globally installed, however the script can be tweaked to support Nodemon locally installed in the project directory.

Install NodeJS
sudo apt install node -y
To globally install Nodemon:
   npm -i -g nodemon
Locally install Nodemon:

npm install
Use your text editor of choice and in panda-manager, search for a line that says:

nodemon server.py ${port}
Change this line to the following:

npx nodemon server.py ${port}
In order to use panda-manager, the command must be prefixed with "bash", i.e bash panda-manager. To use the command without the prefix, add it to PATH. Environment variables may reside in different locations. This guideline suggests .bash_alias, although other files like .bashrc can be used

Create a file named .bash_alias in your home directory if does not already exist

Use your text editor of choice and add the following lines at the end of the file (replace /project/dir/ with the full path to the project directory):

# Panda server's manage utility
PATH=$PATH:/project/dir/
Thereafter, either source the file.

source ~/.bash_alias
panda-manager can now be fully utilized! Use it to install dependencies. When prompted, enter Y.

panda-manager --download modules
Use panda-manager to launch the server

panda-manager --start
To customize the server settings, you can change values in the configuration file settings.ini. Click here to read the documentation for this file. To read the documentation for panda-manager, click here

