### Multiple cores for the server (24 cores). The client and server containers are on two different machines
![media_streaming_remote_multicore](https://user-images.githubusercontent.com/72558613/172608961-9eb0a992-168f-4714-b784-816b9d046ea5.jpeg)

### Single core for the server. The client and server containers are on a single machine. 
httperf utilizes 6 processes which means 600% is the max CPU utilization for the clients. The server could successfully handle 192 sessions/s. After this point, the server's throughput reduces. Accordingly, the server's CPU utilization, bandwidth usage, and simultaneous connections also shrink. The reason is the significant failure rate at loads higher than what the server could sustain. The benchmark exhibits two failures: client timeout, and running out of ports. When the reason for failure is only client timeouts, we expect that the server can sustain the throughput and bandwidth usage to serve the requests that are not timed out. The results exhibit this behavior when the load increases from 192 to 204 sessions/second. However, when the benchmark runs out of ports to make new connections, the throughput, both client and server CPU utilization, and bandwidth usage drop because no new session is generated for some time until new ports become available. It may take some minutes to have a free port since one session has to terminate, and then, the corresponding port remains in the timed_wait state for two minutes.  
![media_streaming_sc_pf](https://user-images.githubusercontent.com/72558613/173322312-8374baa8-eb4b-4645-9653-7d6216059cdc.jpeg)


### Two cores for the server. The client and server containers are on a single machine. 
![media_streaming_2cores_pf](https://user-images.githubusercontent.com/72558613/173322510-6390a1dd-6063-4260-ab8f-fa7242a1b448.jpeg)


 
