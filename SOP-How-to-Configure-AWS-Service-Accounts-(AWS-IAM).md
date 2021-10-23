## SOP - How to Configure AWS Service Account (AWS IAM)

### Background: 

Jenkins required access to bean stalk in order to be able to deploy the application.  So a service account in AWS had to be created in order for this to happen.

### Create Service Account:

1. Log into AWS web Console.

1. Search for IAM in the "Search for service" search dialog box.

1. Click on, "Users".

1. Click on, "Add users".

1. Create a name for the service account in the, "User name" dialog box: i.e. `jenkins-svc`.

1. Select, "Access key - Programmatic access".

1. Click, "Next: Permissions".

1. Click, "Next: Tags".

1. Click, "Next: Review".

1. Click, "Create user".

   #### Note... your user account will not have any permissions, but we will take care of this in the next steps.

1. Make sure to copy the "Access key ID", and "Secret access key" for later use.

1. Click, "Close"

### Create Group:

1. Click, "User groups".

1. Click, "Create group".

1. Create a name for the new group in the, "User group name" dialog box: i.e. `jenkinsbeanstalk-gp`.

1. Locate the name of your i.e. `jenkins-src` account to add to the, "Add users to the group - Optional"

1. Type, `bean` in the the search bar under to "Attach permissions policies - Optional". 

1. Select the policy name, "AdministratorAccess-AWSElasticBeanstalk".

1. Select, "Create group".

### All done!
