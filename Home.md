Welcome to the MyCodeLab wiki!
## Tips of Working Day 

### Linux/Bash Terminal cmd
**1. Bring running process background/foreground or stop**

   * Bring to background

    $ Ctrl+z --> bg

   * Bring it background to foreground

    $ fg

   * Send it to background again

    $ bg

   * List multiple running background processes with pid

    $ jobs -l

   * Then bring a specific job to the foreground

    $ fg %<job_number>, e.g., fg %1

**2. Divert error message away**

    $ ... 2>/dev/null

**3. List files with size**

    $ ls -l [--block-size=K|M|G|etc] {can be MB (10^6 bytes) or MiB (2^20 bytes)}

**4. Bash File Tests**

    $ if [ -? file_or_path ]

-? Flag | Criteria Checked | Description
-- | -- | --
-e | Exists | True if the file or directory exists.
-f | Regular file | True if it exists and is a regular file (not a directory or device).
-d | Directory | True if it exists and is a directory.
-h | Symbolic link | True if it exists and is a symbolic link.
-L | Symbolic link | Same as -h, but also checks if it resolves to a valid target.
-b | Block device | True if it exists and is a block special file (e.g., hard drive).
-c | Character device | True if it exists and is a character special file (e.g., keyboard).
-p | Named pipe | True if it exists and is a FIFO (named pipe).
-S | Socket | True if it exists and is a socket.
-s | Non-zero size | True if it exists and its size is greater than zero.
-t | Terminal | True if the file descriptor is associated with a terminal. Often used as if [ -t 0 ] to check if stdin is a terminal.
-r | Readable | True if the file exists and is readable by the current user.
-w | Writable | True if the file exists and is writable by the current user.
-x | Executable | True if the file exists and is executable by the current user.
-g | SGID bit | True if the file has the set-group-ID permission.
-u | SUID bit | True if the file has the set-user-ID permission.
-k | Sticky bit | True if the sticky bit is set (mostly used on directories).
-O | Owned by user | True if the file is owned by the current user.
-G | Owned by group | True if the file is owned by the same group as the current user.
-N | Modified | True if the file was modified since it was last read.
-z | Zero length string | True if the length of string filename is Zero.
-n | Not empty string | True if the string length of filename is Not empty.
-v | Variable set | To check if a variable is set.

### OpenCV on Linux
1. Get OpenCV by either
   * Download from OpenCV [Installation in Linux ](http://sourceforge.net/projects/opencvlibrary/?source=typ_redirect) and unzip it as following, or<pre>
     my_machine:~/my_working_directory$ unzip opencv-3.0.0.zip</pre>
   * Fetch from the Git Repository<pre>
     my_machine:~/my_working_directory$ git clone https://github.com/Itseez/opencv.git</pre> 
2. Build with examples
   <pre>
   my_machine:~/my_working_directory$ cd opencv-3.0.0$
   my_machine:~/my_working_directory/opencv-3.0.0$ cmake -DBUILD_EXAMPLES=ON
   my_machine:~/my_working_directory/opencv-3.0.0$ make 
   </pre>

3. Install to system<pre>
   my_machine:~/my_working_directory/opencv-3.0.0$ sudo make install</pre>

4. [Using OpenCV 3 on Qt Creator 3.2 (Qt 5.3)](http://rodrigoberriel.com/2014/11/using-opencv-3-qt-creator-3-2-qt-5-3/)

### Screenshot with javaScript
1. Install npm (package manager for Node.js)
   <pre>my_machine:~$ sudo apt-get install npm</pre>

2. Install Grunt CLI
   <pre>my_machine:~/GIT$ sudo npm install -g grunt-cli uglify-js</pre>

3. Install html2canvas
   <pre>my_machine:~/GIT$ git clone --recursive git://github.com/niklasvh/html2canvas.git</pre>

4. Work html2canvas with Grunt
   * Change to the project's root directory.
     <pre>my_machine:~/GIT$ cd html2canvas
   * Install project dependencies with npm install.
     <pre>my_machine:~/GIT/html2canvas$ npm install</pre>
   * Run Grunt with grunt.
     <pre>my_machine:~/GIT/html2canvas$ grunt</pre>
   

### GIT server

**Mirror repository**

    user@my.server.name:~$ git init --bare url_new_repository.git
    user@my.server.name:~$ git clone url_old_repository.git
    user@my.server.name:~$ cd url_old_repository
    user@my.server.name:~$ git push --mirror url_new_repository.git

**Mount remote Samba file system**

Remote smb file system can be mounted as local file system

    user@my.server.name:~$ sudo apt-get install smbfs (or 'cifs-utils' in recent Linux distribution like Ubuntu 14.04 LTS)
    user@my.server.name:~$ sudo mount -t cifs //my_samba_share_point(or 192.168.1.1)/usb1 /mnt/samba --verbose -o user=<username>,dom=<domain_name>

Without step 1, you will see <code>mount: unknown filesystem type 'smbfs'</code> or <code>mount: wrong fs type, bad option, bad superblock on ...</code>

Now you are able to use Samba share point as a normal git repository, e.g.,:

    user@my.server.name:~$ git clone git@my.server.name:/mnt/samba/git/my_project.git

**SSH service**

SSH service should be running if your want git server to work. This can be checked by running __service__ as below:

    user@my.server.name:~/GIT/project$ service --status-all
    ......
     [ - ]  ssh

Otherwise start SSH daemon as following [instruction](https://help.ubuntu.com/community/SSH/OpenSSH/Configuring)

**Insufficient permission for adding an object to repository database**

If you have trouble to clone or push your project like following:
 
    user@my.server.name:~/GIT/project$ git push
    ......
    Total 14 (delta 0), reused 0 (delta 0)
    remote: error: insufficient permission for adding an object to repository database ./objects
    remote: fatal: failed to write object
    error: unpack failed: unpack-objects abnormal exit
    To git@my.server.name:/opt/git/project.git/
     ! [remote rejected] master -> master (unpacker error)
    error: failed to push some refs to 'git@my.server.name:/opt/git/project.git/'

Then it's because your have wrong user and group permissions on your Git servers file-system, like: 

    user@my.server.name:/opt/git/project.git$ ls -l
    ......
    drwxr-xr-x 4 root root 4096 Nov 17 12:26 objects

Do simply

    $ sudo usermod -a -G git username

Wrong solution was:

The git repository has to be owned by the user and also his group. For example change the repository to be owned and grouped by git: 

    sudo chown -R git:/home/git/project.git/

and change access rights as:

    sudo chmod -R ug+w /home/git/project.git
    sudo chown -R git:git /home/git/project.git

You should get:

    user@my.server.name:/opt/git/project.git$ ls -l
    ......
    drwxr-sr-x 4 git git 4096 Nov 18 16:17 objects

### GIT client

#### Show history of a file

    $ git log -p -- path/to/file
View author of each line
    $ git blame -- path/to/file
View all modifications of a commit
    $ git show <hash>
Compare two commit 
    $ git diff <hash 1> <hash 2> -- <path/to/file>

<!--EndFragment-->
</body>
</html>

#### In case of failed to push
Run a Git Integrity Check

    $ git fsck --full

Try to Repair the Repository
> Delete the corrupted pack file (be cautious):

    $ rm .git/objects/pack/pack-228c67329cc0b971816e93f728e0d99a2985215e.*

> Then run:

    $ git repack -a -d
    $ git prune

> This repacks all objects and removes unreachable ones.

Clone a Fresh Copy
> If the corruption persists:
> * Clone the repo to a new directory:

    $ git clone https://github.com/chenx77/MicroCode.git new-repo

> * Copy your changes from the old repo to the new one.
> * Commit and push from the new repo.

Disable Compression Temporarily
> If the issue is memory-related (common on low-RAM systems), reduce Git's memory usage:

    $ git config --global pack.threads 1
    $ git config --global pack.windowMemory 100m
    $ git config --global pack.packSizeLimit 100m
    $ git config --global pack.deltaCacheSize 100m

> This helps Git avoid overloading your system during push.

Check Remote Health
> Sometimes the remote itself is corrupted. If you control the remote (e.g., a bare repo on a server), run:

    $ git fsck --full

> on the remote to verify its integrity.

#### Reset Url
    $ git remote set-url origin user@111.222.333.444:/home/git/Tester.git

#### Subtree
**Extract a subtree**
Suppose you have a source directory with many files and subdirectories,
and you want to extract the lib directory to its own git project.
Here’s a short way to do it:

First, make the new repository wherever you want:

    $ <go to the new location>
    $ git init --bare

Back in your original directory:

    $ git subtree split --prefix=lib --annotate="(split)" -b split

Then push the new branch onto the new empty repository:

    $ git push <new-repo> split:master

**Add subtree** and keep commit log

    $ <go to existing git location>
    $ git subtree add --prefix=sub-path [--squash] git.site/sub-path.git master

You can omit the --squash flag, but doing so will increase the number
of commits that are included in your local repository.

#### Branch

**Rename** a remote branch as following won't work:

    $ git branch -rm remotes/origin/branchA remotes/origin/branchB
    error: refname refs/heads/remotes/origin/branchA not found
    fatal: Branch rename failed

Instead here is a two step operation. First you push the old branch into its new name, and then you remove the old branch. It can be done with these commands:

    $ git push origin origin/branchA:refs/heads/branchB
    $ git push origin :branchA

**Create** a new branch

    $ git branch branch-name

**Check** out (= switched to) a branch

    $ git checkout branch-name

**Switched to a new** branch

    $ git checkout -b branch-name

**Merge** my_branch into master

    $ git checkout master
    $ git merge my_branch
    Merge made by recursive.
     README |    1 +
     1 files changed, 1 insertions(+), 0 deletions(-)

Check log before merging

    $ git checkout master
    $ git pull
    $ git checkout branch
    $ git log ..branch (? or master..) # if you're curious
    $ git merge origin/branch # to update your local test from the fetch in the pull earlier

Merge without commit, diff partially

    $ git checkout !OneJedi (then update files)
    $ git commit -am 'A summary comment' 
    $ git checkout master 
    $ git merge !OneJedi --no-commit --no-ff
    $ git add whatever files... (or use git gui)
    $ git merge --abort
    $ git diff --staged >diff.txt

**Delete** old merged branch

    $ git branch -d the_remote_branch
    $ git push origin :the_remote_branch

**Launch graphic mergetool** helping to solve conficts

    $ git mergetool
    merge tool candidates: kdiff3 tkdiff xxdiff meld gvimdiff opendiff emerge vimdiff
    Merging the files: changelog.txt

    Normal merge conflict for 'changelog.txt':
      {local}: modified
      {remote}: modified
    Hit return to start merge resolution tool (opendiff):

#### Tag

**List** tag with time

    $ git log -1 --format=%ai v0.21

    $ git log --tags --simplify-by-decoration --pretty="format:%ci %d %s"

    $ git log --decorate

more --pretty="format:" https://git-scm.com/docs/pretty-formats

**List** tag with messages

    $ git tag [-l] -n

**Add** a new tag

    $ git tag -a v1.2 -m 'version 1.2' [<commit checksum (or part of it) if tag later, like:> 9fceb02]

**Amend** an old tag message

    $ git tag <tag name> -f -m '<new message>'

**Delete** a remote tag

    $ git tag -d v0.5
    $ git push origin :refs/tags/v0.5

**Tag an old commit**
 
    $ git tag -a v1.2 9fceb02 -m "Message here"

**Describe** tag with commits since last tag

    $ git describe [--tags] --long

    v2.5-0-deadbeef
    ^    ^ ^
    |    | |
    |    | SHA of HEAD
    |    number of commits since last tag
    last tag

**Sharing** tags

    $ git push origin v0.65
    Counting objects: 50, done.
    Compressing objects: 100% (38/38), done.
    Writing objects: 100% (44/44), 4.56 KiB, done.
    Total 44 (delta 18), reused 8 (delta 1)
    To git@xxx.com:yyyyyyyy/zzzzzz.git
    * [new tag]         v0.65 -> v0.65

**Force to update** already existing tag on remote

    $ git push -f --tags
    Enumerating objects: 3, done.
    Counting objects: 100% (3/3), done.
    Delta compression using up to 4 threads
    Compressing objects: 100% (3/3), done.
    Writing objects: 100% (3/3), 502 bytes | 27.00 KiB/s, done.
    Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
    To https://github.com/my_deposit/xyz.git
     + f71bdc1...a24e3f6 v2.0.0 -> v2.0.0 (forced update)
     + e60688e...0ee40d6 v2.1.0 -> v2.1.0 (forced update)
     + 9c51629...2ef85c6 v2.9.0 -> v2.9.0 (forced update)

#### Miscellaneous

**Stash**

    $ git stash
    Saved working directory and index state WIP on lumia-camera-integration: 1955efd
     Nar (150714.2) lumia-camera-integration
    HEAD is now at 1955efd Nar (150714.2) lumia-camera-integration

    $ git stash drop
    Dropped refs/stash@{0} (af8e52107299a8829a1c0389223fad0f98d9a707)

    $ git stash apply
    Recover removed 

**Amend** the commit message

    $ git commit --amend -m "New commit message"
    $ git push --force-with-lease (sync to remote, or)
    $ git push --force <remote> <branch>

**Delete** a pushed commit

    $ git reset --hard <sha1-commit-ID>

If you already pushed it, you will need to do a force push to get rid of it...

    $ git push origin HEAD --force

**One line log**

    $ git log --pretty=oneline
    b66167761f99f0dd3e5097bd6be5b6b90b91a115 correct rate reaches 95.86%
    12a53bad6b16174ab1ffc7454af1151b340c5c8b d3dgesture - spaces clean
    ...

**Rebase** has to be after commit

    $ git commit 
    $ git pull --rebase

**Clone** without username/password

Use ssh instead http, we can avoid giving username/password during push/pull. But of cause you have to have your .ssh/id_rsa.pub, .ssh/id_rsa and .ssh/known_hosts in place.

    $ git clone ssh://snc@source.nokia.com/esp-asw-nwp/git/<repository>

Use https can avoid username

    $ git clone https://myusername@source.nokia.com/esp-asw-nwp/git/<repository>

**Check git settings**

    $ git config --list
    ...
    remote.origin.url=ssh://snc@source.nokia.com/<repository>/git/<repository>
    ...

**Patch**

    $ patch -p5 < bug.patch

### Apache

**Keep it running**

    C:\Program Files (x86)\Apache Group\Apache2\bin>apache -k start

Or any one of following:

    -k start: tell Apache to start
    -k restart: tell running Apache to do a graceful restart
    -k stop|shutdown: tell running Apache to shutdown
    -k install: install an Apache service
    -k config: change startup Options of an Apache service
    -k uninstall: uninstall an Apache service 

If Apache2 alone doesn't work, try utilize Apache24, that may start some other service behind:

    C:\Program Files (x86)\Apache Group\Apache2\bin>apache -k shutdown
    C:\Program Files (x86)\Apache Group\Apache24\bin>httpd -k start
    C:\Program Files (x86)\Apache Group\Apache2\bin>apache -k start

### Picture paths on Windows phone

"C:\Data\Users\PUBLIC\Pictures\Camera Roll"

<pre>Windows Phone
&#9500;&#9472;&#9472;&#9472;C:.
&#9474;   &#9492;&#9472;&#9472;&#9472;Data
&#9474;       &#9492;&#9472;&#9472;&#9472;Users
&#9474;           &#9492;&#9472;&#9472;&#9472;PUBLIC "[Other ]Pictures"
&#9474;               &#9500;&#9472;&#9472;&#9472;Pictures
&#9474;               &#9474;   &#9500;&#9472;&#9472;&#9472;Camera Roll "{9ae241c6-e6cc-4080-a2ba-245e0f7c47c5}"
&#9474;               &#9474;   &#9474;   &#9500;&#9472;&#9472;&#9472;WP_20131113_001.jpg
&#9474;               &#9474;   &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
&#9474;               &#9474;   &#9474;
&#9474;               &#9474;   &#9500;&#9472;&#9472;&#9472;Saved Pictures "{1e544589-04c4-492f-87ca-294a52149279}"
&#9474;               &#9474;   &#9474;   &#9500;&#9472;&#9472;&#9472;downscaler0_781122864117168.jpg
&#9474;               &#9474;   &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
&#9474;               &#9474;   &#9474;
&#9474;               &#9474;   &#9492;&#9472;&#9472;&#9472;Screenshots "{c9ab957d-a9c1-48f3-b0bd-ce27fab279e7}"
&#9474;               &#9474;       &#9500;&#9472;&#9472;&#9472;wp_ss_20131129_0001.png
&#9474;               &#9474;       &#9492;&#9472;&#9472;&#9472;[other images]
&#9474;               &#9474;
&#9474;               &#9500;&#9472;&#9472;&#9472;dlna-icon.png
&#9474;               &#9492;&#9472;&#9472;&#9472;[other images]
&#9474;            
&#9492;&#9472;&#9472;&#9472;D:.
    &#9492;&#9472;&#9472;&#9472;Pictures
        &#9500;&#9472;&#9472;&#9472;Other "Other"
        &#9474;   &#9500;&#9472;&#9472;&#9472;1981_06_20_0000.jpg
        &#9474;   &#9500;&#9472;&#9472;&#9472;[other images]
        &#9474;   &#9500;&#9472;&#9472;&#9472;BMP "BMP"
        &#9474;   &#9474;   &#9500;&#9472;&#9472;&#9472;BMP_2304x1296(3MPix)_24BPP_BigBuckBunny_8.7MB.bmp
        &#9474;   &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
        &#9474;   &#9492;&#9472;&#9472;&#9472;TIFF "TIFF"
        &#9474;       &#9500;&#9472;&#9472;&#9472;TIFF(jpeg)_5335x2999(16MPix)_Sign_17Mb.tiff
        &#9474;       &#9492;&#9472;&#9472;&#9472;[other images]
        &#9474;
        &#9500;&#9472;&#9472;&#9472;Sample Pictures "{4915925E-FB2A-11DE-AE1C-DD6355D89593}"
        &#9474;   &#9500;&#9472;&#9472;&#9472;sample_photo_00.jpg
        &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
        &#9474;
        &#9500;&#9472;&#9472;&#9472;Camera Roll "{9ae241c6-e6cc-4080-a2ba-245e0f7c47c5}"
        &#9474;   &#9500;&#9472;&#9472;&#9472;WP_20131105_11_42_37_Pro.jpg
        &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
        &#9474;
        &#9500;&#9472;&#9472;&#9472;Screenshots "{c9ab957d-a9c1-48f3-b0bd-ce27fab279e7}"
        &#9474;   &#9500;&#9472;&#9472;&#9472;wp_ss_20131104_0001.png
        &#9474;   &#9492;&#9472;&#9472;&#9472;[other images]
        &#9474;
        &#9492;&#9472;&#9472;&#9472;Saved Pictures "???"
            &#9500;&#9472;&#9472;&#9472;???
            &#9492;&#9472;&#9472;&#9472;[other images]
</pre>