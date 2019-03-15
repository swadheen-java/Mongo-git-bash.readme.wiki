Mongo:
 
 
1. Install mongo:
 
https://treehouse.github.io/installation-guides/mac/mongo-mac.html
===================================================
 
Using brew:
 
* Open the Terminal app and type brew update.
* After updating Homebrew brew install mongodb
* After downloading Mongo, create the “db” directory. This is where the Mongo data files will live. You can create the directory in the default location by running mkdir -p /data/db
* Make sure that the /data/db directory has the right permissions by running
* > sudo chown -R `id -un` /data/db
* > # Enter your password
* Run the Mongo daemon, in one of your terminal windows run mongod. This should start the Mongo server.
* Run the Mongo shell, with the Mongo daemon running in one terminal, type mongo in another terminal window. This will run the Mongo shell which is an application to access data in MongoDB.
 
===================================================
 
Manual Installation:
 
* Go to the MongoDB website’s download section and download the correct version of MongoDB.
* After downloading Mongo move the gzipped tar file (the file with the extension .tgz that you downloaded) to the folder where you want Mongo installed. In this case, we’ll say that we want Mongo to live in our home folder, and so the commands might look something like this:
* > cd Downloads
* > mv mongodb-osx-x86_64-3.0.7.tgz ~/
* Extract MongoDB from the the downloaded archive, and change the name of the directory to something more palatable: > cd ~/ > tar -zxvf mongodb-osx-x86_64-3.0.7.tgz > mv mongodb-osx-x86_64-3.0.7 mongodb
* Create the directory where Mongo will store data, create the “db” directory. ou can create the directory in the default location by running mkdir -p /data/db
* Make sure that the /data/db directory has the right permissions by running
* > sudo chown -R `id -un` /data/db
* > # Enter your password
* Run the Mongo daemon, in one terminal window run ~/mongodb/bin/mongod. This will start the Mongo server.
* Run the Mongo shell, with the Mongo daemon running in one terminal, type ~/mongodb/bin/mongo in another terminal window. This will run the Mongo shell which is an application to access data in MongoDB.
* To exit the Mongo shell run quit()
* To stop the Mongo daemon hit ctrl-c
 
===================================================
 
To get the data dump:
 
$ mongodump --host=VA33DLVMDB304.wellpoint.com --port=37043 --username=nimbusDev --password=ArR\&GX8Z --authenticationMechanism=SCRAM-SHA-1 --db=LTSS1D --gzip --ssl --sslCAFile=/Users/ag17333/lab/root_chain.pem --out=/Users/ag17333/dev/lab/devdump
 
 
mongodump --host=va33tlvmdb302.wellpoint.com --port=37043 --username=nimbussit --password=Nim18SIT --authenticationMechanism=SCRAM-SHA-1 --db=LTSS1S --gzip --out=/Users/AG17333/dev/lab/qadump1
 
===================================================
 
 
Restoring the dump in local machine:
 
$ cd /Users/ag17333/dev/lab/
$ mongorestore --gzip --host=localhost qadump
 
 
 
 
 
 
Terminal commands:
 
Terminal commands:
 
 
1. To print java_home: “echo $(/usr/libexec/java_home)”
2. To find file in Textedit: “open -e .bash_profile”
3. To edit file in Vim 
    1. vim filename
    2. Press “I” to get into insert mode
    3. Start typing what you want
    4. Press esc to come out of insert mode
    5. Press “:wq” to write and quit the vim mode
 
 
/Applications
 
 Git commands:
 
 Creating branch locally first and sent it to remote later:
* git checkout -b <branch-name> # Create a new branch and check it out
 
* git push <remote-name> <branch-name>  # <remote-name> is typically origin
OR
git push -u origin your_branch
 
Teammates can reach your branch, by doing:
git fetch git checkout origin/your_branch
 
To list all the braches :
*  git branch -a 
 
 
