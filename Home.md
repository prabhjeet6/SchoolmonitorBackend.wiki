Future improvements for a possible version 2:

1.Complete Rewrite of StudentDataUploadServiceImpl for better performance, to use Streaming read API for Excel.
Ref: https://mvnrepository.com/artifact/com.monitorjbl/xlsx-streamer/0.2.3

2.Gender Field should be moved to Credential table from Student and Teacher tables respectively
3.teaherEmailId and sturdentEmailId fields must be moved to Credential, they may have impact on Student Data Upload API.

4.Constants should be moved out into a properties file.
