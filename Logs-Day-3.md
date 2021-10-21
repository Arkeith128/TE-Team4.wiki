Build Server( east1, project) --> we installed all the needed plugins, github, beanstalk to name few 

The team worked on deploying a static website from the S3 bucket as a fallback plan. 
	Created an S3 bucket and uploaded the html file to the bucket. 
	Went to bucket properties and enabled the bucket to host static website. 
	Change the permission of html file to public and the static website works. 
	
The team worked on getting a custom application deployed using beanstalk, the source code is at github, Jenkins will be used to automate the process of deployment 
	Used build server from (east 1)
	Webserver is currently at (west2)
	Downloaded the sample application and changed the html code 
	Pushed the new/updated code to Github
	Jenkins was configured to get the source code from the repo(Github) and push it to Beanstalk(west 2 )
	Checked the update and it worked. 
	Made a Test Pipeline(cloned working pipeline) in order to protect the working configuration of Jenkins 
	
Summary: The team is at the point where we have a working build server with Jenkins configured, webserver(west2-Oregon), sample source code and a test environment to work/practice on. 

Task for tomorrow: Try and change the source code to do cooler stuff. 
