To build application with PRODUCTION profile set -D variable:

1.Add this code in the build.gradle file:
------------------------------------------------------------------------------------------------------------------
bootRun {
jvmArgs = ["-Dspring.profiles.active=production"]
}
------------------------------------------------------------------------------------------------------------------

OR

2.Run application with environment variable spring.profiles.active=production in your IDE:
![image](https://github.com/TarasProrok/notes-app/assets/117946476/96ce17a8-7091-457c-ac93-6bdd332f556c)


