JudgeLite was designed to be as **simple to use** as possible. Because of this, the setup process is very simple and easy to follow!

## Installation

### Linux

1. [Install Docker](https://docs.docker.com/engine/install/) by following the instructions on the linked page. If you aren't comfortable with the command line, there is also a [convenience script](https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script) available.
2. Make a new empty directory somewhere (this is where JudgeLite's data will be stored).
3. Download the `run_judgelite.sh` script from the latest release by running the below command.
```sh
$ curl -O https://raw.githubusercontent.com/Giantpizzahead/judgelite/master/run_judgelite.sh
```
4. Edit the `run_judgelite.sh` script with your preferred text editor. Change the value of the `SECRET_KEY` variable (at the top of the file). This is the password you will use to login to JudgeLite.
5. Execute the `run_judgelite.sh` script as the superuser by running the below command. You may have to wait a few minutes for the script to complete.
```sh
$ sudo sh run_judgelite.sh
```
... and that's it! Yep. That simple. Your own JudgeLite instance is now up and running!

### Windows

(Note: It's not recommended to run JudgeLite on Windows in an official environment. However, this would be really useful for testing out your problems locally as you're creating them.)

1. [Install Docker Desktop](https://www.docker.com/products/docker-desktop) by downloading the installer from the linked page.
2. Make a new empty folder somewhere (this is where JudgeLite's data will be stored).
3. Copy the code from the `run_judgelite.bat` batch script ([link](https://raw.githubusercontent.com/Giantpizzahead/judgelite/master/run_judgelite.bat)), and paste it into a local file.
4. Edit the `run_judgelite.bat` script by changing the value of the `SECRET_KEY` variable (at the top of the file). This is the password you will use to login to JudgeLite.
5. Execute the `run_judgelite.bat` script by double clicking it. You may have to wait a few minutes for the script to complete. (Note: If you'd like to log JudgeLite's output, make sure to leave the console window open.)

... and that's it! JudgeLite is now up and running on your Windows machine!

## Next Steps

Now that JudgeLite is setup, it's time to create some problems to submit to! Luckily, this is really simple as well! Take a look at the [Creating Problems](https://github.com/Giantpizzahead/judgelite/wiki/Creating-Problems) wiki page for an introduction on how to create problems.