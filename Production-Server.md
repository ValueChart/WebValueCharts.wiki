
The production copy of Web ValueCharts (WVC) is hosted on a server whose web address is [valuecharts.cs.ubc.ca](http://valuecharts.cs.ubc.ca/). This instance of WVC is publicly accessible to anyone who visits it, and is the only way to access and use the application outside of obtaining the source code and locally hosting it. [valuecharts.cs.ubc.ca](http://valuecharts.cs.ubc.ca/) is the only non-development version of WVC publicly available for use, meaning that it is very important it is always running, bug free, and up to date. The two main concerns relating to keeping the production copy working is that releases are properly versioned, and that the server is properly updated.

## Versioning

### Semantic Versioning

WVC uses semantic versioning. Semantic versioning is a simple numbering system that allows for coherent tracking and management of software versions. All semantic version numbers are as follows: 

 **MAJOR.MINOR.PATCH**, 

where the MAJOR is the version number incremented to record versions that complete important development milestones, MINOR is the version number incremented to versions that add functionality to the application but do not complete a milestone, and PATCH is the number incremented to record versions that fix issues or bugs in the application.   

Please see [semver.org](http://semver.org/) for a rigorous definition of semantic versioning.

### Creating new Versions

A new version of WVC should be created according to the semantic version scheme laid out above every time WVC changes are pushed the production server. Additionally, the production server copy of WVC should always be updates to the most recent version of the project. This greatly facilitates recording what and when changes are made to the public face of the project and also allows for easy identification of what commit the production copy is running, since version numbers are matched to commits. Such information is very useful when trying to locate and solve bugs found by WVC users.

Creating a new version of WVC is can be done using the following procedure:

 1. Navigate to the releases page of the WVC project by following this [link](https://github.com/ValueChart/WebValueCharts/releases) or by:
  - Navigate the WVC github page.
  - Click the releases button on the home page.
 2. Click the "Draft a New Release" button.
 3. Enter the new version number in the "tag version" input. It should be correctly incremented from the previous version using the scheme from above and should have the prefix "v".
 4. Enter a suitable title and description for the new version. 
  - The title should explain main differences from the last version.
  - The description should explain in detail the differences from the last version.
 5. Click the "Publish Release" button.


## Production Configuration

The configuration of the production WVC involves two separate servers. A NGINX reverse proxy server listening on port 80 is used to direct HTTP requests from web clients to the private port 3000. The actual WVC server listens to port 3000 and handles the requests. Responses from the WVC server are returned to NGINX, which then redirects them to the web clients.

### NGINX

Using NGINX has the key advantages of allowing for control of how external requests to the server are handled. For example, requests to different domains can be directed to different servers listening on internal ports. This kind of flexibility would not be possible if the WVC' custom server was set to listen on port 80 as it would then be responsible for handling all HTTP requests. Additionally, NGINX is extremely fast because it uses an event-drive architecture similar to NodeJS. The result is that the production application remains fast and is much more flexible than otherwise possible.

NGINX is configured by the file location at the "/etc/nginx/sites-available/default" system path. Editing the "default" configuration is what allows requests to specific URLs to be directed to different internal ports. NGINX also has a great deal of functionality that goes far beyond what we use it for and much of it can be implemented by changing the configuration settings. 

The NGINX reverse proxy should always be running on the development server. If it crashes, or the development environment is restarted, the reverse proxy can be restarted using the command:

    sudo service nginx restart


### PM2

The WVC custom server created in the "WebValueCharts.js" file and can be run using NodeJS. However, this will run the server in the current terminal window rather than as a service. It could be run in the background using the "&" suffix, but this difficult to manage and restart. Instead, the production server uses **PM2**. **PM2** is a process manager for NodeJS processes that makes it easy to daemonize (turn into a service) NodeJS processes. It allows daemonized processes to be managed without difficulty and without sorting through the set of active processes. 

**PM2** processes can be started using:

    pm2 start {file_name}

stopped using:

    pm2 stop {file_name}

and active processes can be viewed using:

    pm2 status


### MongoDB

The production server interfaces with a MongoDB database running on the same machine. This is where all the user account data and ValueChart data are stored. It is necessary to ensure that the database is running at all times. If the website is running but users cannot login or view any charts, try restarting the database with:

    ``sudo systemctl start mongod.service``

### Changes to Source Code Necessary for the Production Server

There are three aspects of the development source code of WVC that must be changed in order for the application to work properly on the production server. These changes are:

1. The base tag in the "index.html file" must be changed from

``<base href="http://localhost:3000">``

to 

``<base href="http://valuecharts.cs.ubc.ca">``

The reason behind this change is simple. The href attribute of the base tag in the "index.html" must always be the base URL that the application is accessed from for Angular 2's routing to work properly. During development, when WVC is only being hosted locally, the base URL that the application is accessed from is always "http://localhost:3000". However, the URL changes to "http://valuecharts.cs.ubc.ca" in the production environment. Therefore, the href attribute of the base tag must be updated to the production URL so that client-side routing will work on the production instance.

2. The lines

<!--  Configure SystemJS -->  

		<script src="systemjs.config.js"></script>
		<script>
			System.import('client').catch(function(err){ console.error(err); });
		</script>

in index.html should be deleted and a new ``script`` tag must be added after the ``body`` tag:

	<script src="client/build.js"><script>

3. The line of code in the "WebValueCharts.ts" file that actually starts the server must be changed from

``webValueCharts.listen(3000);``

to

``webValueCharts.listen(3000, '192.168.2.100');``


This change simply sets to the application to listen to port 3000 of the internal IP address of the production server, which is necessary for requests redirected by NGINX to reach the WVC server.


Both of the above changes must always be made before WVC will work in the production environment.

## Compiling for Production

The client-side of the project can only be deployed to the production environment when it has been compiled and bundled using the angular ahead-of-time (aoh) compiler and **Rollup**. This can be done with the command

	npm run build

This will generate ``client/build.js``, which is the built project bundle. However, it is possible to encounter issues with compiling and bundling the client on the server if the server's NodeJS version is not up to date. In such a situation, it is often easier to run npm run build on your own machine and then to secure copy the build file to the server using `scp`. See (Building the Client for Production)[https://github.com/ValueChart/WebValueCharts/wiki/_new] for more information about the ahead-of-time compiler and Rollup.

## Deploying Updates to Production

1. SSH into the production server. 

2. Change directories from your user directory to the application directory using:

    ``cd ../public/WebValueCharts``

3. Stop the previous WebValueCharts process using:

    ``pm2 stop WebValueCharts``

4. Stash the production changes (see above) using:

     ``git stash``

5. Checkout the master branch using:

     ``git checkout master``

6. Retrieve the updates to the WVC repository using:

     ``git pull``

7. Set the application to be at the new version using:

    ``git checkout tags/{version_number}``

 where {version_number} is the number of the new version. Don't forget the "v" prefix.

8. Apply the production changes on top of the new version using:

     ``git stash apply``

9. Compile the new version using:

     ``tsc``

10. Generate the production build using:

     ``npm run build``

11. Restart the WebValueCharts process using:

    ``pm2 start WebValueCharts.js``


### Troubleshooting

If the website does not load, make sure all the necessary processes are running by executing: 

    sudo netstat -peanut

You should see a WebValueCharts process, two nginx processes (one on port 80 and one on port 2700), and one mongod process. If any of these is not running, use the appropriate command to restart it:

    1. pm2 start WebValueCharts.js
    
    2. sudo service nginx restart

    3. sudo systemctl status mongod.service

If this does not work, it might mean that the machine IP address has changed, in which case you will need to update the IP address in the configuration file for the NGINX proxy server located at /etc/nginx/sites-available/default.

**If the website loads but users cannot log in, make sure that the MongoDB database is running by executing the command:**

    sudo systemctl status mongod.service

If the status is not active, restart the database with:

    sudo systemctl start mongod.service

If this does not work, it might mean that the host machine crashed and left MongoDB in a bad state, in which case further repair is be needed. Contact Emily at ehindalong@gmail.com for details.

