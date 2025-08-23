# Roboshop-catalogue
Login with Your USER  ===> Browser the Products ===> Try to Add the Product to your CART

When USER Checkout it show the List of Countries, based on user selected Country it will show the COST Details and Final Payment Amount  

When you Click on "Pay Now" it show the Error 

<img width="583" height="411" alt="image" src="https://github.com/user-attachments/assets/f05c6c03-9623-42fb-80cb-f665b8747e87" />

#### For that We need "Payment" Module
```
OUR Goal ===> Pay now should show that payment is done along with order id<
```
<img width="822" height="335" alt="image" src="https://github.com/user-attachments/assets/e302fc6b-951b-4f1d-9ba5-0c10234940e4" />

#### Also When User Login Back, it show the order history.

<img width="917" height="397" alt="image" src="https://github.com/user-attachments/assets/64a4f663-26af-4e51-8446-3794ddd94c5c" />


# Project Flow
<img width="1045" height="992" alt="image" src="https://github.com/user-attachments/assets/6cea2fe9-7aa5-4b0a-a13c-3b013ce1e4eb" />

## One PRoblem HERE

Thousands of People will do the payments at a time ==> All the request will go to "PAYMENT" Module
PAYMENT Module will do the Payment and generate the order-ID and send it to "Dispatch-Server"
		
"PAYMENT" Module will have the capability to make the Payment, But Without Failure it will deliver the "Order-ID" and "USER-Information" to the  "Dispatch-Server" is also important but PAYMENT module alone will not do that Thing

1. In these Thousands of PYMENT Request there is chance to Miss any user PAYMENT Tracking, so the money will deduct from user but nothing Happen to them
2. For suppose "If Dispatch-server" Down ==> there is a chance that your PAYMENT "ORDER-ID" and "user information" will gone
```
For this we use "Message Queue servers" like Kafka, RabbitMQ
```

## What is Messaging Queue

Basically we have 2 types of Communication
			
		1. Synchronous communication
		2. Asynchronous communication

<img width="923" height="368" alt="image" src="https://github.com/user-attachments/assets/7e785963-3a02-4d17-857c-010a29d763dc" />

```
These "Message Queues or Message Brokers" comes under Asynchronous communication
```
<img width="791" height="214" alt="image" src="https://github.com/user-attachments/assets/2544eb13-c671-4607-8091-4c67063d4a15" />

# What we need to do to Achieve these

### Setp:1 => setup Message Queue 
Setup "RabbitMQ" which act as Message Queue for or Project -> Refer "RabbitMQ.md"

### Setp:2 => setup App-Tier 
Setup "Payment Module" which Makes Payment and generate Order-id -> Refer "Payment.md"

### Setp:3 => setup Web-Tier 
Setup "Frontend" which Redirect Traffic from Frontend to Payment Server to get the Details -> Refer "frontend.md"
