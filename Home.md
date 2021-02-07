Future improvements for a possible version 2:

1.Complete Rewrite of StudentDataUploadServiceImpl for better performance, to use Streaming read API for Excel.
Ref: https://mvnrepository.com/artifact/com.monitorjbl/xlsx-streamer/0.2.3


2. Student Data Upload API should be reviewed because of recent application logic changes.

3.Constants should be moved out into a properties file.

4.Below configurations need to be changed, when moving to prod as currently, it is pointing to localhost in dev.
  Register Domains/Host for captcha: https://www.google.com/recaptcha/admin/site/**
  Generate Site Key:https://www.google.com/recaptcha/admin/create

5.A check should be there to make sure emailId is unique

6. GMail API can be configured with G suite's developer Admin Console, set up a project and 'App Password'

7. Contact number length should be increased



