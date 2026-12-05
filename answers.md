POST probe number 1
Status code: 201
number of devices:5

POST probe number 2 
Status code: 201
number of devices: 6

PUT attic number 1
Status code: 200
number of devices: 6

PUT attic number 2
Status code: 200
number of devices: 6

DELETE fridge number 1
status code: 200 
number of devices:5

DELETE fridge number 2
status code: 404 
number of devices: 5

POST was not idempotent because sending the same request twice added another device. 

PUT was idempotent because sending the same request twice left the system in the same state.

DELETE  was idempotent after the first request remove the device, sending it again did noy change the state of the system.  
