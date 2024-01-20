# How to install robotpy and extras
1. Ensure that you have the file requirements.txt, pyproject.toml along with python and a virtual environment to install these into. 
2. First run the command "pip install -r requirements.txt". Make sure that everything goes well, the files are installed, and that there are no errors. This will install are primary packages along with robotpy.
3. Next run the command "python -m robotpy sync". Make sure you don't see a very fancy graphic saying robotpy. You want to see a lot of messages showing files being downloaded, and it should open a command prompt. When they are finished downloading click enter to close the command prompt.
4. Congratulations, you now have the files needed to run the robot.

# How to install robotpy and the extras to the robot.
1. Be connected to the robot. I found less errors when I was directly tethered to the bot, but I've gotten it to work both tethered and untethered. 
2. When you are connected make sure that python is installed on the bot.
3. If you are connected and python is installed, run the command "python -m robotpy deploy", this installs the packages you have in the "pyproject.toml" onto the bot, and then deploys it.
4. It will run some tests(or at least try to), if these test errors you can bypass them to continue downloading the files.
5. It will probably take a while, so let it take its course. If you interrupt the download you may need to reflash the roboRio.
6. If "python -m robotpy deploy fails to install packages, run the command "python -m robotpy installer install [package name]".

# How to deploy code to the robot
1. The command "python -m robotpy deploy" is used to deploy code to the robot. It runs tests to hopefully prevent the code from crashing, then checks the installed packages and then installs any missing packages. Then it deploys the code to the bot. 

# Docs
1. For more info on the updated commands look at: [RobotpyDocs](https://robotpy.github.io/)

# Notes
1. Commands 2 is still in beta so when it leaves beta we will need to change the pyproject.toml.
2. If you want to install individual packages instead of all at once like what we are currently doing with the pyproject.toml, comment out the "all" and uncomment the packages you want. You need to add a comment after each package.
> * The command "python -m robotpy sync" has struggled with installing different packages instead of all at once, so be careful when doing it.

