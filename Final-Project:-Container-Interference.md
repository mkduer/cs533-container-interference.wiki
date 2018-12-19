### Overview

Containers were developed as a way to isolate software from its environment and ensure that an application works uniformly despite the potential differences encountered in porting applications across various environment types. Applications within containers share many resources, from container-specific resources like the container engine and OS kernel, to multicore processing resources, like main memory, networks, and CPU [2].  Resource sharing also means that software running in one container can cause spatial and/or temporal interference with software running in another container [2]. When containers run simultaneously on the operating system, they inevitably interfere with each other while competing for shared kernel resources. For our project, we experimented with containers running simultaneously on the operating system with the goal of quantitatively measuring resource interference with specific regard to CPU, network and memory resources. We examine the effects of interference between containers running either competing or independent microservices—both when given access to all available resources and when the resources are constrained using cgroups. Additionally, we also test whether interference occurs between containers when they are using less than 100% of a particular resource.  

### Environment
Our test machine was a dedicated server running Fedora 28 on a Core 2 Quad Q8400 with 6 GB RAM on a wired, GbE local network. Our network tests required a second computer; we used another system running Fedora 28 on a Core i7-4930K with 16 GB RAM connected to the same GbE local network with no other network traffic during the tests. We ran Fedora containers on this server which ran benchmarking tools aimed at throttling kernel resources. Specific benchmarking tools were as follows: Linpack for CPU, iperf3 and NGINX for network, and STREAM for memory. 

### CPU
We examine the effects of interference between containers running either competing or independent microservices—both when given access to all available resources and when the resources are constrained using cgroups. Additionally, we also test whether interference occurs between containers when they are using less than 100% of a particular resource. 
In the baseline tests, an unrestricted container (L) running Linpack averaged around ~19 GFlops, which is equivalent Linpack’s performance when run natively (nL). The 2-CPU restricted (Lr2) baseline and another 2-CPU restricted (L<r2) running reduced Linpack (partial CPU-usage) measured 14.13 GFlops and 9.75 GFlops respectively.


One might expect that, with two containers running Linpack simultaneously, each container would be able to perform roughly as many GFlops as the Lr2 baseline. However, this was not the case. When no restrictions on the CPU were placed, both containers showed CPUs performing ~8 GFlops on average — by far the worst performance of all the cases. Even when the containers were restricted to two mutually exclusive CPUs, their performance was worse than Lr2’s. The evidence suggests that temporal interference occurred between the two containers. 


In order to see whether CPU interference would occur between heterogeneous applications running in different containers, we ran Linpack in one container and a benchmarking tool called “stress” in another. “Stress” is a tool to generate workloads. We had “stress” create a process that would repeatedly allocate and deallocate large portions of memory while Linpack ran. This was in order to see whether the CPU performance for a container would be negatively affected by another container stressing a different type of resource. In this case, CPU performance was inhibited (see ‘L v s’ and ‘Lr2 v s’ in the graph above). The average number of GFlops dropped to just under 10, both when no restrictions on the container’s CPU access were made and when the two containers were restricted to 2 mutually exclusive CPUs.


The reduced tests (represented by the < symbol) intentionally ran Linpack with less than 100% CPU usage. For consistency, the reduced benchmark was run with the same parameters as the reduced baseline test, L<r2, that measured 9.75 GFlops. To achieve the reduction, the number of equations passed as a Linpack parameter was reduced from 1000 (non-reduced tests) to 500 (reduced tests). Considering the fact that the containers would not use the total available CPUs, it was expected that no interference should occur. The results showed otherwise:


The tests are shown in pairs following the baseline (L<r base) test. The first test running reduced Linpack in an unrestricted container versus full Linpack running in another unrestricted container (L< versus L)  shows that CPU-contention can slow down the reduced Linpack container. The following tests of L<r2 versus Lr2 containers run with explicitly pinned CPUs. The first container is pinned to CPUs 0,1 and the second container is pinned to CPUs 2,3. Despite the explicit pinning, both containers show a drastic drop in GFlops with the reduced Linpack container down 5.46 GFlops from the reduced baseline 9.75 GFlops, and the non-reduced Linpack down 9.78 from 14.13 GFlops. This interference is evident in every reduced Linpack test that runs on restricted CPUs with the L<r2 versus Lr2 and L<r2 versus L<r2 tests showing the worst performance of 3.2 GFlops in the reduced and restricted Linpack containers.


All of the test variations from the Linpack versus Linpack, Linpack versus memory-intensive microservice, and reduced Linpack tests show measurable interference between containers. One could conjecture that the containers themselves may create some overhead, thus reducing CPU performance. However, our measurements compare with baseline measurements that would factor in such overhead. In some cases, restricting the CPUs so they were pinned to specific containers did seem to mitigate some of the interference, but our conclusion is that interference was quantitatively evident in CPU measurements.


### Network
In network performance, there are two metrics of primary importance, throughput and latency. We used the iperf3 benchmark to test for throughput interference among up to 32 containers, and we used the NGINX web server coupled with a web server benchmarking tool, wrk, to investigate container interference in both throughput and latency under more realistic conditions. We performed three test sequences. First, we established baselines for performance of Docker containers vs. native application instances for iperf3. Second, we tested groups of iperf3 containers to investigate whether many competing containers would experience overall throughput losses or unfair sharing of the network interface. Third, we tested NGINX servers alone and in competition, where we found evidence of container interference in real-world applications. We conducted all tests with 60-second durations and repeated them to verify that we received consistent results.


Our test system’s hardware configuration presented challenges in searching for network-based interference because of differences in power among key components of the system. The Realtek Gigabit Ethernet (GbE) NIC was fast relative to the CPU and also placed substantial load on the CPU to process network activity. Meanwhile, the CPU was susceptible to memory bottlenecks due to the system’s unusually slow RAM. These bottlenecks required us to adapt our benchmarks in search of network-based container interference. We discuss these issues where relevant.


We began by testing iperf3 benchmarks in eight different configurations to understand iperf3 and Docker’s behaviors. We ran the client in two configurations, native and Dockerized, on the test system. For each client configuration, we ran the server in two configurations, native and dockerized, first on the test system and then on another, more powerful system running on the same local network. We found that Docker achieved similar performance to native iperf3 clients and servers, with one exception: when we ran the iperf3 server in a Docker container on the test machine, performance dropped by about two-thirds. To avoid this issue, we ran the client container (which was able to report more detailed statistics) on the test machine and the server container on the more powerful machine in all subsequent iperf3 tests.
Our second test sequence examined multiple, competing iperf3 containers in various configurations. We ran 1, 4, 8, and 32 simultaneous containers, without limiting their bandwidth:


The combined throughput remained consistent in all cases, ranging from 932 to 944 Mbps compared to a baseline of 940 Mbps with only one container running. The bandwidth was shared evenly as well. Although there were a handful of outliers (the greatest being 46.1 Mbps vs. a median of 27.75 Mbps with 32 simultaneous benchmarks), nearly all competing iperf3 containers in each benchmark achieved virtually identical throughput.


We also tested 8 iperf3 containers with each limited to 116 Mbps (about 1/8 of the expected combined throughput). Each container achieved 116 Mbps exactly. Throughout our iperf3 benchmarks, we were unable to detect any network-based container interference.


In our third benchmark series, we turned our attention to NGINX-based tests for both throughput and latency. We ran two NGINX containers serving static files, a 1.8 GB Fedora ISO to simulate large Web requests and a 1 KB file of random data to simulate small Web requests. We ran the wrk Web server benchmarking tool on a second machine to continuously download a given file for the duration of each test:
  

First, we established baseline performance of a single benchmark running unopposed, downloading either the Fedora ISO or the 1 KB file. The Fedora ISO benchmark achieved 873 Mbps throughput.  The 1 KB file benchmark, however, was limited by the test system’s single-thread CPU performance to about 138 Mbps.


With our baselines established, we ran a Fedora ISO benchmark and a 1 KB file benchmark simultaneously, serving each file from a different NGINX container while allowing the containers to share the available CPU cores. The Fedora ISO download throughput was only slightly reduced, but the 1 KB file throughput was cut in half. Next, we used cgroups to pin 2 CPUs to each container. This increased the 1 KB file throughput by 11 Mbps, but the Fedora ISO benchmark continued to monopolize the network interface. The overall throughput dropped by  37-45 Mbps, which strongly indicates that the containers were interfering with each other.


This test sequence also allowed us to compare network latency on the 1 KB file benchmarks. Running unopposed, the 1 KB file benchmark achieved 0.742 ms latency on average. When competing with the Fedora ISO benchmark, the 1 KB file benchmark’s latency doubled to 1.48 ms. This was a noteworthy increase, but the overall latency was still quite low. Assigning CPUs to the containers dropped latency to 1.28 ms. 


Based on these latency figures, the Fedora ISO benchmark certainly did not prevent the 1 KB file benchmark from sending data in a timely fashion. However, even with low latency overall, the 1 KB file benchmark’s doubled latency might account for its halved throughput. With such a small payload, the server would inevitably spend much of its time exchanging messages with the client, e.g. to negotiate connections and initiate downloads. These two-way exchanges are sensitive to latency. As a result, doubling the time required for such exchanges might indeed cut the server’s throughput in half. By contrast, the Fedora ISO benchmark primarily consisted of sending data to the client, an operation that in general is mostly immune to network latency.


### Memory
The memory benchmark we chose, STREAM [4], measures memory bandwidth (in MBs per second), and the corresponding time to compute simple vector kernels. This benchmark runs on vectors that are much larger than the available caches, presumably increasing the rate of cache misses. We compiled STREAM using vectors comprised of 10,000,000 elements (76.3 MB per array). On our test machine the level 1 caches are 64 KB and the level 2 caches are 2048 KB.  The main determinant of performance is bandwidth to main memory (and perhaps also the cost of TLB misses). Since the memory access pattern is regular the prefetchers are probably accessing data before it is needed [1]. Therefore this benchmark measures bandwidth and not latency. The benchmark runs four operations: COPY, SCALE, ADD and TRIAD, which are listed in Table 1. Each operation is run ten times and the best time is used to calculate the bandwidth.

 
Table I: Operations of STREAM 
Name	Kernel	Bytes per Iteration	FLOPS per iteration
COPY	a[i] = b[i] 	16	0
SCALE	a[i] = q*b[i] 	16	0
ADD	a[i] = b[i]  + c[i]	24	1
TRIAD	a[i] = b[i] + q * c[i]	24	2
FLOPS: floating point operations per second


To test the effect of container interference on memory bandwidth, we ran several instances of docker containers on our test system. Our baseline test consists of a single Fedora OS image running STREAM. All our tests use STREAM running on top of a Fedora OS image. In addition, all of our containers were pinned to a single cpu (cpu 0). Our second test ran STREAM in a continuous loop in one container, while STREAM was run on a second container. Our third test ran two instances of STREAM inside the same container in two separate processes. The results from the tests were as follows: 


Number	Test Configuration
1	Single Container: Baseline
2	STREAM + STREAM: separate containers
3	STREAM + STREAM: same container
4	STREAM + Stress: same container
5	STREAM: baseline w/ cgroup
6	STREAM + STREAM: sep. cont. w/ cgroup


These first three tests show obvious container interference, just as we would suspect, as the result of oversubscription of resources. The rates for all four operations in tests 2 and 3 are down from the baseline. In contrasting inter (Test 2) and intra (Test 3) container interference, we get better per test memory throughput when the processes are co-located inside a container rather than in separate containers. This is consistent with the findings of Jha et. al. 2018 [3]. However co-located processes still have less bandwidth measured for STREAM than a single container running a STREAM. Therefore, as we anticipated, interference does cause reduces memory bandwidth. 


Test 4 runs another resource intensive process (but not as memory intensive) collocated inside the same container as a process running STRESS. The results are nearly identical to baseline and we find no evidence of interference. To test the contention in a more realistic environment, we used docker’s built in memory management tooling (which relies on cgroups) to limited the allocated memory to a single container.. We replicated both the the baseline test and a test with separate containers both running STRESS (i.e. Test 2), but with each container limited to 1 GB of memory. This configuration allowed ample memory overhead with two containers running (approximately another 1 GB).  The results are in test 5 and 6 respectively. We expect to see a similar difference from baseline (i.e. between test 5 and 6) as with the memory unlimited container (as with tests 1 and 2). However the results of test 6 are surprising. 

Difference of baseline vs. Two Containers
Unlimited RAM	Limited RAM
COPY	0.41	0.51
SCALE	0.41	0.43
ADD	0.46	0.45
TRIAD	0.46	0.45
Formula: (baseline - new result) / baseline


To discern the differences between limited and unlimited memory containers, we calculated the percent reduction from baseline for each case. The results in Table 7 show that the differences for each function are nearly identically different for the memory limited and memory unlimited cases. The exception is the first function, COPY, which runs 10 percent worse in the memory limited container than in the memory unlimited container. Other than in this one case, which appears to be an outlier, we find no evidence that limiting container memory allocation changes memory bandwidth interference. There is no justification in our model that limited RAM should limit memory bandwidth. 

### Conclusion
In conclusion, we found container interference in CPU-, network-, and memory-focused tests. Our CPU Lr2 and L<r2 tests fell well short of baseline values despite having dedicated CPU cores. When running alongside a memory stress test, the L and Lr2 tests again fell well short of baseline, even though the CPUs were not oversubscribed. Our networking tests found evidence of interference among competing Web server instances, both in latency and in throughput. Our memory tests found clear interference when running multiple memory-intensive benchmarks. Finally, we found that co-locating applications in the same container could reduce interference significantly. Our results support the notion that multiple containers can interfere with each other substantially, even if they each have dedicated resources.


### References
[1] Felter, Wes, Alexandre Ferreira, Ram Rajamony, Juan Rubio, July 2018, “An Updated Performance Comparison of Virtual Machines and Linux Containers”. IBM Research Report. Available: https://domino.watson.ibm.com/library/CyberDig.nsf/home . 
[2] Firesmith, Donald, (2017, September 25). Virtualization via Containers. Available:
https://insights.sei.cmu.edu/sei_blog/2017/09/virtualization-via-containers.html
[3] Jha, Devki Nandan, Saurabh Garg, Prem Prakash et. al.,  “A Holistic Evaluation of Docker Containers for Interfering Microservices” in 2018 IEEE International Conference on Services Computing, San Francisco, CA, USA, July 2-7, 2018. Available: IEEE Xplore, https://ieeexplore.ieee.org/document/8456398 
[4] McCalpin, John D., “Memory Bandwidth and Machine Balance in Current High Performance Computers”, IEEE Computer Society Technical Committee on Computer Architecture (TCCA) Newsletter, December 1995. [Online]. Available: https://www.researchgate.net/publication/51992086_Memory_bandwidth_and_machine_balance_in_high_performance_computers 
