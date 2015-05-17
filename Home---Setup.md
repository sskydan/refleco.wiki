**guide assumes Linux env**

### Things to download
0. jdk 7
1. git -- `sudo apt-get install git`
2. eclipse (luna) -- `sudo apt-get install eclipse`
3. egit (optional eclipse git plugin) -- Eclipse -> Help -> Marketplace -> search "egit"
4. scala eclipse plugin -- Eclipse -> Help -> Marketplace -> search "scala"
5. sbt -- "http://www.scala-sbt.org/release/docs/Getting-Started/Setup" -> dl and open deb package
6. (sbteclipse -- should be pulled in by default through *dataServer/project/plugins.sbt*)

### Repository access
#### authentication
To be able to access the gitlabs repo from your computer you'll need to set up authentication (either ssh or user/pwd)
1. Create an ssh key set (private and public) you can do this locally or on gitlabs
2. Add the ssh public key to either gitlab account or your local machine's default ssh keyfile
3. (egit only) You'll need to manually go to eclipse's ssh2 settings page in settings and add the public key (at least I had to)

#### cmdline git
- `git clone git@gitlab.com:reflecho/refleco.git <folderName>`
- Add the entire repository: In eclipse, Import -> Git -> Projects from Git -> Existing local repository -> Import as general project
- Add the scala projects: In eclipse, New Scala Project -> set Location to filesystem location of one of the projects (library, coreEngine, etc..)

### Compiling and running
- Browse to one of the scala projects in your shell/terminal
- `sbt [-J-Xmx4096M] [-J-Xms4096M] [-J-XX:+CMSClassUnloadingEnabled] [-J-XX:+UseConcMarkSweepGC]` (see note 3)
- > `container-start`
- Other useful sbt commands: console(start scala REPL), clean, reload, compile, run, container-stop, exit
- **Finally, run `sbt eclipse` (see note 1)**

### Git workflow
A lot like [github flow](http://scottchacon.com/2011/08/31/github-flow.html) also see [gitlab flow](https://about.gitlab.com/2014/09/29/gitlab-flow/)

#### cmdline git
1. `git checkout -b $feature_name`
2. Write code. Commit changes `git commit -am "My feature is ready"`
3. Push your branch to GitLab `git push origin $feature_name`
4. Review your code on commits page
5. Create a merge request from gitlabs ui

#### egit
1. Git Repositories view -> Branches.Remote Tracking -> right click on origin/master -> create branch

    **Branch name:** $feature_name

    **When doing a pull:** Rebase commits of local ...

    **Tick** "Checkout new branch"
2. Write code. Commit changes with Git Staging view
3. Push your branch: Git Repositories view -> Branches.local -> right click on $feature_name -> push branch

    **Branch name:** $feature_name

    **When doing a pull:** Rebase commits of local ...
4. Review your code on commits page
5. Create a merge request from gitlabs ui

### Notes
1. We use sbt (scalaBuildTool) for building and testing scala code. sbt is standard for scala projects and will probably be easier than dicking around with eclipse. For all project settings *and dependencies* please check build.sbt (for now) 	This means that if you modify build.sbt the code will be correct but eclipse will not know. Therefore, after modifications, run *sbt eclipse* and refresh your eclipse project. You will need to go into the coreEngine, foundation and library directories and run sbt eclipse to get working projects for eclipse.
2. sbt uses the Maven repository
3. sbt options: ClassUnloading and ConcGC are useful if you want to re-run applications in a single sbt session, as otherwise sbt will leak memory in permgen quite quickly
