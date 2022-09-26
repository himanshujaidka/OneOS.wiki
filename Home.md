Welcome to the OneOS wiki!
## Overview
OneOS is a distributed middleware for running edge computing applications, which follows the POSIX standards. The objective is to create software that deals with both heterogeneity and dynamism in order to help developers as well as management services.

> Before moving further read this small intro about [ThingsJS](https://github.com/himanshujaidka/OneOS/wiki/ThingsJS-Intro)

### Features of OneOS
1.) Using the POSIX interface to preserve the portability of user applications.

2.) Provides a single system image of the network to provide location and failure transparency.  

3.) Having a programming interface for the distributed platform using Domain-specific language(DSL).

4.) Processes will be able to run on different runtimes and are connected via pipes and will be easily migrated to 

different runtimes.

5.) Supports distributed data-flow pipelines.

6.) As a comparison to [ThingsJS]([ThingsJS](https://github.com/DependableSystemsLab/ThingsJS)), OneOS run the video-streaming app 3 times faster.

## High-Level System Design

[Explanation of high-level system design](https://github.com/himanshujaidka/OneOS/wiki/High-Level-System-Design)

### Let's understand with the video-surveillance example
![video-surveillance app img](https://ieeexplore.ieee.org/mediastore_new/IEEE/content/media/9708727/9708918/9708969/9708969-fig-1-source-large.gif)

1. The 5 components of this app are written in javascript and initially using the ThingsJS framework. 
2. While breaking down the application we can quickly deploy the components across various devices.
3. In this example each component is written in javascript using the things-js module.
4. In this example applications are using PubSub for communications
5. Through ThingsJS API we will provide the interface to the platform.
6. We observe that the APIs are related to data logistics.
7. Now revisit the example by using POSIX standards instead of pubsub services used by the ThingsJS API.
8. In a single host version the logic for the communication of the application is written separately.
9. This would help to differentiate between the communication and storage logistics from the application.
10. You can get a better picture of this from [here](https://github.com/himanshujaidka/OneOS/wiki/Code-for-the-5-components-using-pubs-services.).
11. In this way we can simply use the same components in any other applications by simply changing the communication protocols.
12. This will also make the application portable and flexible.
13. **Need for the I/O interface**: after adopting the standard I/O interface such as POSIX, it would be easier to adopt the new framework and there is not much cost in writing the new application. We can easily reuse the application logic.
14. **Distributed Operating System**: We can easily distribute this example which was written using POSIX services to another OS without any change in the API.

## Implementation
1. We choose Javascript for writing the prototype of the OneOS.
2. Runtime is also written in javascript, and currently, it supports JavaScipt, WebAssembly, and Python programs.
3. It is a single-threaded execution and an event-driven model makes it insignificant to build Actor systems.

## Experimental Setup and Results
1. We run some benchmark applications on ThingsJS and OneOS and then compare the execution time and average throughput of the communication between the processes.
2. Our observation mainly answered all these questions i.e.

   2.1. Does OneOs reduce programming overhead?

  Answer: Compare the lines of code between OneOS and ThingsJS. In OneOS the code is decreased by 24% of the average. The reduced code size suggests a 
          decrease in the programming labor. After this, the code for OneOS is more portable.
   
   2.2. Does OneOS introduce additional latency between the user application and the underlying platform?
   
  Answer: We compare the benchmark performance after deploying a native Linux pipeline versus the OneOS virtual pipeline. As a result, OneOS middleware adds about 42% latency overhead for each message. The overhead consists of 3 components i.e. a.)serialization,b.) deserialization and c.) redirection.

   2.3. How does OneOS compare to a standard IoT platform in terms of performance?

   Answer: After running benchmarks on OneOS and ThingsJS and ThingsJS+emq, we compare the performance with each other and as a result it is clear that OneOS executes about 3.2x faster than average. [click here for image](https://github.com/himanshujaidka/OneOS/wiki/_new)

  
   2.4. Is OneOS able to provide failure transparency?

  Answer: Once the failure is detected in the system, the OneOS scheduler selects the live node and restarts the process on it. The estimated time between the node failure detection and to recover is 1 second. And the failure detection latency depends on the heartbeat rate of the consensus protocol.For future work we need to add further support for the failure tolerance.

                                        Benchmark applications

***

![9708969-table-1-source-large](https://user-images.githubusercontent.com/58654018/191337795-8468f3cd-9025-405c-96bd-7f4b82fbce6e.gif)


3. So from the above example you can easily get a better picture of the difference between the execution of ThingsJS and OneOS.

## Future work

1. Need to design OneOS scheduler for the constraints entered by the user through DSL, which would select the appropriate runtimes to deploy the pipeline.
2. As of now we are not taking care of the energy consumption so in future we are looking for more optimized way to save the energy.
3. We want to run more legacy applications without source code so there is need to widen the support of OneOS.
4. We also want to support more complex many-to-many data flow in our DSL.
5. We also want to extend the failure tolerance capabilities, by adding support for preemptive migration to prevent the loss of process state.