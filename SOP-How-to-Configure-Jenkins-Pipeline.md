# SOP - How to Configure Jenkins Pipeline

1. Installed Plugins
  - AWS Elastic Beanstalk Publisher Plugin
  - Gradle (Optional)
  - Maven (Optional)
  - Github (Optional)
  - SSH Plugin
 
2. Configure Jenkins
  - Inserted IAM Access Keys for AWS Beanstalk

3. Setup Build Job
  - Created Team4 folder
  - Made Freestyle Project
  - Github SCM: https://github.com/Arkeith128/TE-Team4.git
  - Pointed project to AWS BeanStalk and S3