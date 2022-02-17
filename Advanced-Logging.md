If you have an error that is particularly hard to track down, or if your debugging statements are getting lost in the swarm of logging messages that appear on startup, there is a full ELK stack in Docker Compose that you can use to track down issues.

## Warnings
The ELK stack is disabled by default because you need 5.2GB of RAM free to run the logging platform. Do not attempt to run the ELK stack unless your system has at least 12 GB of memory installed. Additionally, the ELK stack can be very CPU intensive and requires at least 4 cores dedicated to the Docker Engine. Before attempting to run the ELK stack, click the settings button in Docker Desktop. Navigate to the `Resources` tab. Make sure that you have at least 6 GB of memory and 4 CPU cores dedicated to Docker. If you change these values you will need to restart Docker to apply them. If you are on Windows 10/11 and have WSL2 installed, you do not need to change these values as Windows automatically allocates resources as they are needed.

## Launching the ELK stack with the application
1. Make sure that the Docker Compose stack is not running.
2. In your console, run `docker-compose --profile=debug up`.
3. Confirm that the application is running at `https://localhost` or `http://localhost:8080` (this may take longer than usual).

## Configuring Kibana
Kibana is the web GUI that you use to explore your logs. Every time you restart your stack, you will need to configure the index filter.
1. After following the directions above, go to `localhost:5601`. This page can take up to 3 minutes to display from when the stack is launched.
2. Navigate to the hamburger menu on the left and click on `Discover`.
![image](https://user-images.githubusercontent.com/4678601/154395761-adef3ffc-8f39-4644-83dc-5a3daedfb8e5.png)
3. There should be a blue button asking you to create an index pattern. Click this button.
4. Enter `logstash*` as the name, and select `@timestamp` as the timestamp field. Click create index pattern.
![image](https://user-images.githubusercontent.com/4678601/154395965-7e6a1417-20e0-4b7e-92c2-bfe4fb1b6589.png)
5. Click the hamburger menu again and select `Discover`.
6. You should see log entries start to come in. You may need to click the blue refresh button.
7. Use the search bar to search for what you are looking for. Search for "KQL" on Google for advanced query techniques.
![image](https://user-images.githubusercontent.com/4678601/154396282-45c3023d-2154-4562-a8e6-f42650edbe92.png)


