This project runs different modules of the web app separately in different containers. We use Docker for our containers.

Our MySQL database is launched in a Docker container from [the official MySQL Docker image](https://hub.docker.com/_/mysql/). 

Below is a how-to guide for launching the MySQL database in a local container for testing purposes.



# 1. Install Docker

Download and install Docker desktop from [docker.com](https://www.docker.com/). Follow all set-up steps. You may be required to register a new account.

You need have Docker desktop running to complete the next steps.



# 2. Run the container creation script

In the root folder of the repository is a bash script called "make_containers_NO_API.sh". This script will create and launch the MySQL docker containers.

You should be able to run the script in the terminal using the `bash` command.



Creating the container for the first time may take a while because the MySQL image needs to installed. You may need to run the script a second time to get all containers working.



When complete, you should be able to see two containers running in the Docker Desktop window with the names "mysql-server-visual-survey" and "mysql-server-visualization".

You can come back to this window to start and stop the containers whenever you need to.



Now you should be able to access the pages without database errors.



Changes to the database will persist even when stopping the container or rebooting your computer.

You can reset the database by deleting it from the Docker Desktop window and running the bash script again.



# Accessing the MySQL terminal

With the MySQL container running, you can access the MySQL terminal with the command `docker exec -it mysql-server-visual-survey mysql -u visualsurvey -p`.

`mysql-server-visual-survey` and `visualsurvey` are the default names for the server and the user respectively which were defined in the bash script.

for the visualization database, use `visualization` instead of `visualsurvey`.



If you are using a Windows terminal, you may have to prefix the command with `winpty`.



You will be prompted to enter a password. The default password is "password".



Some example commands:

`SHOW DATABASES;` will show you a table of the databases.

`USE visualsurvey;` will switch you to the visual survey database.

`SELECT * FROM users;` will display a table of all registered users. Each entry will include an id, name, and ciphertext password.



# Troubleshooting

If you cannot get the bash script to create the Docker container, double check that Docker is running with the command `docker version`. If the command fails, then Docker is not running or has not been set up correctly.



If Docker is running, you can try installing the MySQL image with the command `docker pull mysql` first before running the bash script again.



If you have trouble running/accessing the login page, confirm that all dependencies have been installed by entering the command `npm install`.