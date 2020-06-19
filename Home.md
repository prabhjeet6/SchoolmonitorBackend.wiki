Future improvements for a possible version 2:

1.Complete Rewrite of StudentDataUploadServiceImpl for better performance, to use Streaming read API for Excel.
Ref: https://mvnrepository.com/artifact/com.monitorjbl/xlsx-streamer/0.2.3

2.Gender Field should be moved to Credential table from Student and Teacher tables respectively
3.teaherEmailId and sturdentEmailId fields must be moved to Credential, they may have impact on Student Data Upload API.

4.Constants should be moved out into a properties file.

5.Below configurations need to be changed, when moving to prod as currently, it is pointing to localhost in dev.
  Register Domains/Host for captcha: https://www.google.com/recaptcha/admin/site/**
  Generate Site Key:https://www.google.com/recaptcha/admin/create


6. OTP sometimes needs to be parsed and padded with zeros on the LeftHand side.
