Welcome to the RobotFramework-1 wiki!

### To config username, password, email

1.git config -global user.name "abc123"
2.git config -global user.email "abc@abc.com"
3.git config -global user.passowrd "abc123"

### To check if the config is correct
1.git config user.name
2.git config user.email
3.git config user.password

### To create local repository
1. Create a new folder first
mkdir RobotAutomation
2. Open to the path using cd command
3. git init

### To commit file to local repository
1. Open to the path using cd command
2. Copy the code to the directory
3. git status 
4. git add .
5. git commit -m "This is a phrase"

### To push file to remote repository
1. git remote add origin "https:github.com/your repository"
2. git remote -v
3. git push origin master

