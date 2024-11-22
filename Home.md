Security Certificate(digital copy) needs to be added in jdk-11.0.19\lib\security and should be moved to jdk-11.0.19\bin with the below command
The command is used to import a certificate into the Java truststore, which is a collection of certificates that Java trusts. The command is as follows:

C:\Users\C0299479\Downloads\Softwares\jdk-17.0.8\lib\security>C:\Users\C0299479\Downloads\Softwares\jdk-17.0.8\bin\keytool -import -trustcacerts -keystore cacerts -storepass changeit -noprompt -alias creditRisk1 -file _.auth.eu-west-2.amazoncognito.com.cer
Picked up JAVA_TOOL_OPTIONS: -Djavax.net.ssl.trustStore=C:\Users\C0299479\Downloads\Softwares\jdk-17.0.8\lib\security\cacerts
Warning: use -cacerts option to access cacerts keystore
Certificate was added to keystore

JAVA_HOME
C:\Users\C0299479\Downloads\Softwares\jdk-17.0.8
JAVA_TOOL_OPTIONS
-Djavax.net.ssl.trustStore=C:\Users\C0299479\Downloads\Softwares\jdk-17.0.8\lib\security\cacerts
M2_HOME
C:\Users\C0299479\Downloads\Softwares\apache-maven-3.8.8\bin
MAVEN_HOME
C:\Users\C0299479\Downloads\Softwares\apache-maven-3.8.8
NODE_HOME
C:\Users\C0299479\Downloads\Softwares\node-v14.21.3-win-x64
Path - %JAVA_HOME%\bin
%MAVEN_HOME%\bin etc.
PGDATA 
C:\Users\C0299479\Downloads\pgdata
POSTGRESQL_HOME
C:\Users\C0299479\Downloads\postgresql-15.3-1-windows-x64-binaries\pgsql


SSH Key:
C:\Users\C0299479>mkdir C:\Users\C0299479\.ssh
C:\Users\C0299479>ssh-keygen -t rsa -b 4096 -C "shravan.gudelli@santander.co.uk" -f C:\Users\C0299479\.ssh\shravan2_key


Your identification has been saved in C:\Users\C0299479\.ssh\shravan_key.
Your public key has been saved in C:\Users\C0299479\.ssh\shravan_key.pub.
The key fingerprint is:
SHA256:TFJYS/6vcLPjGfV+dZS+W2h3hBQfl3Zgtk7a8198ZV4 shravan.gudelli@santander.co.uk
The key's randomart image is:
+---[RSA 4096]----+
|       o+     =oo|
|      .+ .   o *+|
|      . +     = +|
|       + .   * o.|
|        S . o *.E|
|           o . X=|
|        . + . + &|
|         o.* o oB|
|         .=.  .oo|
+----[SHA256]-----+

- Public key should be added in GITLab, private key should be added in Git-Fork followed by passphrase
- Clone the project from GitLab



GitFork:


To push your changes from the develop branch to a new branch called sb3 using the Git Fork plugin, follow these steps:

1. **Create a new branch**:
   - Right-click on the develop branch in the Git Fork plugin.
   - Select "New Branch from Here".
   - Enter the name "sb3" for the new branch.
   - Click "Create Branch".

2. **Switch to the new branch**:
   - Right-click on the newly created sb3 branch.
   - Select "Checkout" or "Switch to sb3".

3. **Commit your changes**:
   - In the Git Fork plugin, you should see the changes you made while on the develop branch.
   - Stage the changes by selecting the modified files and clicking the "Stage" button (or right-clicking and selecting "Stage").
   - Enter a commit message and click "Commit" (or right-click and select "Commit").

4. **Push the new branch to the remote repository**:
   - Right-click on the sb3 branch.
   - Select "Push" or "Push sb3 to origin".
   - This will push the sb3 branch with your committed changes to the remote repository (origin).

After following these steps, your new sb3 branch with the committed changes will be available in the remote repository (e.g., your GitHub fork). You can then create a pull request from this branch to merge your changes into the main repository or another branch.[1][3]

It's important to note that you should always work on a separate branch when making changes, rather than directly on the main branch (e.g., master or develop). This practice follows the Git workflow and makes it easier to manage and review changes before merging them into the main codebase.



When you try to switch branches in Git and you have uncommitted local changes, Git will prevent you from switching branches directly to avoid losing those changes. This is a safety measure to ensure you don't accidentally overwrite or discard your work.

In this situation, you have a few options:

1. **Stash and Reapply**:
   - This option allows you to temporarily stash (save) your local changes, switch branches, and then reapply the stashed changes later.
   - To do this, run `git stash` to stash your changes.
   - Then switch to the `sb3` branch with `git switch sb3` or `git checkout sb3`.
   - After switching, run `git stash pop` to reapply the stashed changes.

2. **Commit Changes**:
   - If you want to keep your local changes as a commit, you can commit them before switching branches.
   - Run `git add .` to stage all your changes.
   - Then run `git commit -m "Your commit message"` to commit the changes.
   - After committing, you can switch to the `sb3` branch with `git switch sb3` or `git checkout sb3`.

3. **Discard Changes**:
   - If you don't need to keep your local changes, you can discard them and switch branches directly.
   - Run `git reset --hard` to discard all your local changes.
   - Then switch to the `sb3` branch with `git switch sb3` or `git checkout sb3`.

It's generally recommended to either stash or commit your changes before switching branches, as discarding changes can lead to data loss if you haven't backed them up elsewhere.

In your case, if you want to keep your local changes and switch to the `sb3` branch, you should choose the "Stash and Reapply" option. This will allow you to safely switch branches without losing your work, and you can reapply the stashed changes later when you're back on the `develop` branch or any other branch you need to work on.


<skipTests>true</skipTests> in properties
-Dmaven.test.skip=true

clean install -Dmaven.test.skip=true
