### Single core for the server. The client and server containers are on two different machines. 
The network bandwidth saturates at 870 Mbps. All failures are client timeouts.
![media_streaming_remote_sc](https://user-images.githubusercontent.com/72558613/173522178-38d6db76-8ce7-4dda-866c-e59321f8f5a8.jpeg)


### Single core for the server. The client and server containers are on a single machine.
The client container saturates at 200 sessions/s and cannot sustain a higher load.  
![media_streaming_sc_pf](https://user-images.githubusercontent.com/72558613/173322312-8374baa8-eb4b-4645-9653-7d6216059cdc.jpeg)


### Two cores for the server. The client and server containers are on a single machine. 
The client container saturates at 200 sessions/s and cannot sustain a higher load.  
![media_streaming_2cores_pf](https://user-images.githubusercontent.com/72558613/173322510-6390a1dd-6063-4260-ab8f-fa7242a1b448.jpeg)


 
