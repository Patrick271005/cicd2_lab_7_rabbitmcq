# cicd2_lab_7_rabbitmcq
## Questions

### 1. What is the difference between a producer, a queue and a consumer?
The Producer sends the message, Queue stores it and consumer takes it and processes it.
### 2. When the worker was stopped, why did the Ready count increase?
No Consumer was connected so messages just built up in the queue waiting to be delivered
### 3. What changed in RabbitMQ Management while the worker was processing a message?
Consumers and unacknowledge were 1 as the message had been delivered but was waiting on a ACK
### 4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?
It means it was accepted for later processing but doesnt guarantee it will be processed or sucessful
### 5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ?
The endpoint is nonblocking so other requests can be served while it waits
### 6. What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?
UNACK could reach two so two messages could be sent at once but still only processed one at a time
### 7. With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?
Two consumers and Unack could get to 2 as each worker could hold one unack
### 8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?
The connection was closed so RabbitMQ just passed it to the next available worker. It can be delivered twice as the first one was never ack
### 9. In your own words, what does an event loop do while an async function is awaiting a network operation?
It pauses the routine, Runs anything available at the time and then resumes the routine when its results are ready
