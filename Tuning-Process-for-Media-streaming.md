### Single core for the server. The client and server containers are on two different machines. 
The network bandwidth saturates at 870 Mbps. 
We measure failure rate as the number of sessions that face any failure during their execution divided by the total number of sessions that are terminated either successfully or failed. Among the different causes of a session failure, two categories are explicitly shown in the figures. First is the client timeout which means whether the client receives a single byte of response for a new connection in a 10-second window. Second is _other_ that in httperf's terminology, refers to specific types of failures among them, running out of ports which terminates a session instantly because httperf cannot establish a connection. This _other_ failure was common before. But with the new PR, _other_ failure is fixed. Therefore, the client timeout is the most significant cause of session failures in the benchmark.
![media_streaming_remote_sc](https://user-images.githubusercontent.com/72558613/173522178-38d6db76-8ce7-4dda-866c-e59321f8f5a8.jpeg)


### Single core for the server. The client and server containers are on two different machines. The client and server communicate over TLSv1.3.
CPU usage increases from ~2% to ~27% at 2.25 sessions/s, they load that the bandwidth utilization saturates. 
![media_streaming_TLS1_3](https://user-images.githubusercontent.com/72558613/174435046-5555fc1d-51bb-455b-9368-28f12c32cbd2.jpeg)


### Single core for the server and 12 cores for the client. The client and server containers are on a single machine.
The client container saturates at 200 sessions/s and cannot sustain a higher load.  
![media_streaming_sc_pf](https://user-images.githubusercontent.com/72558613/173322312-8374baa8-eb4b-4645-9653-7d6216059cdc.jpeg)


### Two cores for the server and 12 cores for the client. The client and server containers are on a single machine. 
The client container saturates at 200 sessions/s and cannot sustain a higher load.  
![media_streaming_2cores_pf](https://user-images.githubusercontent.com/72558613/173322510-6390a1dd-6063-4260-ab8f-fa7242a1b448.jpeg)

 
