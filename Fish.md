# first steps
1. `git clone https://github.com/Crime481/OmuStation.git` - download repository to your pc

2. `py RUN_THIS.py` - basically just run RUN_THIS.py for RobustToolbox engine to be downloaded or smth

3. after running `RUN_THIS.py`, i don't really know what you gotta add to the `OmuStation/RobustToolbox/Robust.Server/server_config.toml` for port forwarding (like so others can join your server), but under `[game]`, you can change the server name and disable role timers
- to change server name use `hostname`, for example `hostname = "Fish Station"`
- to disable role timers use `role_timers = false`

4. `git remote add origin https://github.com/Crime481/OmuStation.git` - adds the fork you cloned to the remotes list marked as origin

5. `git remote add upstream https://github.com/ProjectOmu/OmuStation.git` - adds the repository that has been cloned to the remotes list marked as upstream (basically where the updates actually come from, then crime clicks sync fork. "X commits behind (upstream)" means sync needed because something new got added

6. `dotnet build --configuration Release` - builds the server using .NET 10, i THINK you gotta rebuild the server with every update and change

# updates
`git pull origin master` - pulls update from origin (the fork you cloned) to master branch (the main one)

# stuff
`git status` - checks if you got any changes that arent synced with origin

`git remote` - lists remotes
`git remote add <name> <url>` - adds a new remote
`git remote rename <old name> <new name>` - renames a remote
`git remote remove <name>` - removes an existing remote
`git remote get-url <name>` - gets url for specified remote
`git remote set-url <name>` - sets a new url for specified remote

# if you need more help dm crime
