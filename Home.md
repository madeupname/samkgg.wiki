# Lessons Learned

A big part of this project is to document the challenges and solutions to this approach.

## Builds & Dependencies
* IntelliJ will grumble about not having Gradle files in the root, but it looks like there is no way to make this a traditional Gradle multi-project build. Each function needs its own Gradle build. 
    * https://github.com/aws/aws-sam-cli/issues/3227
* In lieu of a multi-project build, you can add more build logic in via Makefiles. Yes, Makefiles: https://makefiletutorial.com
* Despite the GraalVM term "native image" the SAM package type is still zip. Hence, Lambda layers are allowed. 
* Similarly, the use-container flag passed to "sam build" means it is going to build the functions inside a Docker container. Since it's building a binary for a specific platform, the build runs in that target platform with the necessary dependencies.
* The Kotlin stdlib JDK 8 dependency threw me, but that's the latest version. It still works with JVM 17 targets. 
    * Explained here: https://mbonnin.medium.com/the-different-kotlin-stdlibs-explained-83d7c6bf293 
* AWS SDK v2 is recommended, most importantly since they are claiming it is GraalVM-safe. It was also reworked for faster Lambda cold starts. However, it is possible to include both v1 and v2 in the same project, which could be required given v2 still has not reached feature parity.

## Windows
* You want to run WSL 2 to support Docker.
    * This is possibly just my machine, but Docker Desktop makes the "WMI Provider Host" process suck up CPU, blasting the fans, and none of the solutions I've read fix it. YMMV. 
* Git Bash (MINGW64) seems to support the most commands overall. Cygwin is great, but can't support everything, like Node. There's also Powershell and the Ubuntu shell from WSL 2, but the latter needs Docker Desktop running. Some interactive command line apps only seem to work properly with Powershell.

## GraalVM
* Minimum docs to read:
    * https://www.graalvm.org/22.0/reference-manual/native-image/
    * https://www.graalvm.org/22.0/reference-manual/native-image/BuildConfiguration/
    * https://www.graalvm.org/22.0/reference-manual/native-image/Agent/

One of the biggest challenges with working with GraalVM is configuring it to include what will be needed at runtime and marking what requires reflection. This is eased by using the Tracing Agent (see Agent docs above), which is a runtime Java agent that tracks every time reflection or dynamic behavior is used and stores everything in special config files. The two key ones are resource-config.json and reflect-config.json.

However, the agent can only detect these usages during the run. If your run with the agent skips any classes, methods, even conditional branches, and they would have used reflection, the config files will not get updated and your code can have an error during runtime. However, 

You can see why all GraalVM code seeks to avoid reflection like the plague and why so many libraries are being reworked to be dynamic only during compile-time. A solution to this is to run the agent when you run your tests, assuming your tests have good coverage. Sadly, I was using Spock for tests (huge Groovy fan), and discovered the agent will include everything for Groovy and Spock, which is way too much to wade through. The file is enormous as it is. 

## Logging
My initial choice for logging was [AWS Lambda Powertools](https://awslabs.github.io/aws-lambda-powertools-java/). It looks like a solid library to help you troubleshoot, however, it relies on Log4j 2 which is [not GraalVM friendly](https://issues.apache.org/jira/browse/LOG4J2-2604). 