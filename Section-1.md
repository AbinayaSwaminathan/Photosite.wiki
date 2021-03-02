PROJECT DESCRIPTION
This project provides a gist of photo-sharing Site specifically the comments section with data that is pre-entered into a SQL-Lite database. The project consists of two URLs /user/index which returns a web page that displays a list of all users in the database. The user names are links which when clicked display all the photos for that user. The second URL is of the form /photos/index/id where id is the database identifier for a particular user. When this URL is referenced the application returns a web page displaying all of the photos belonging to that user. For each photo, the application displays the photo itself, the creation time of the photo, and all of the comments for that photo. For each comment, the application displays the time when the comment was created, the name of the user who created the comment, and the text of the comment. The creator for each comment is a link that can be clicked to switch to the photos page for that user.
The application is implemented using Ruby-on-Rails(Model-View-Controller) with SQLite database and deployed into an Amazon EC2 instance. The objective of this project is to understand how to create an application in Ruby on Rails, creating and using a Docker Container, deploying Ruby on Rails system into Docker Container and Docker Container to an EC2 (AWS) instance.
Step by step split-up of the project
⦁	Creating Photo-site Application on local desktop using Rubymine ide
⦁	 Create and use Docker container, deploy Ruby on Rails system into the Docker Container
⦁	 Deploy using the Docker Container to an EC2 (AWS) instance and storing photos in the S3 bucket
Creating Photo-site Application on local desktop using Rubymine ide
1.	Create three Controllers - User, Photo, and Comment Go to Tools-> Run Rails Generator-> Controller. Update the controller files to get data from the database
2.	Create three models- User, Photo, Comment. Go to Tools-> Run Rails Generator-> Model. Along with model files, migration files are created which are updated to create tables in the database.
3.	Migrate the database files after updating using Tools-> Run Rake Task ->db: migrate
4.	Create views for user and photo that implements two URLs /user/index and /photo/index/id
5.	Update the header file in layouts for styling the web page
6.	Update the routes file and add links for both the URLs
Following URLs are created:
localhost:3000/user/index - displays a list of all users in the database.
localhost:3000/user/photo/id – return a web page displaying all of the photos belonging to that user.

https://github.com/AbinayaSwaminathan/Photosite/wiki/Section-1:

URL to YouTube Video (that features going over how you created your EC2 configured instance): 
URL showing launch of EC2 instance: https://github.com/AbinayaSwaminathan/Photosite/wiki/AWS-EC2-Instance-Launching
Creating a Docker Image locally: 
  Youtube link for local docker creation:  Dockerize Photosite Application:

SECTION 2 : Demonstration of Application working -Successfully deployed via Docker & runs

URL showing Deploying photosite as a docker container:https://github.com/AbinayaSwaminathan/Photosite/wiki/Deploying-PhotoSite-Application-to-Docker-Hub-as-a-Container

Screenshots of Photosite Application : https://github.com/arunampalli/PhotoSite/wiki/PhotoSite-Application-Screenshots-from-AWS-EC2

Showing the usage inside the Amazon AWS console: https://github.com/arunampalli/PhotoSite/wiki/Usage-inside-the-Amazon-AWS-console-and-Discussing-EC2-Versus-Elastic-BeanStalk