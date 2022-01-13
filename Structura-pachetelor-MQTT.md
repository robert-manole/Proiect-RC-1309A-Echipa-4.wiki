Structura unui pachet:
* Fixed Header
* Variable Header
* Payload

![](https://user-images.githubusercontent.com/69349750/149327090-be3631d9-2e6e-446f-af7a-72f6d1ef8705.png)

# Fixed Header
![](https://user-images.githubusercontent.com/69349750/149327265-9b5fb6eb-f1a7-41aa-aac6-7b51c10ebc66.png)

## MQTT Control Packet type
![](https://user-images.githubusercontent.com/69349750/149327381-5adcd304-b389-4de4-afc2-4f63aea04f40.png)

# Variable Header
## Connect
![](https://user-images.githubusercontent.com/69349750/149328001-9f96f8e4-56c1-45ca-8a29-4834dbae247a.png)
## Publish
![](https://user-images.githubusercontent.com/69349750/149328153-29c59795-c70a-472e-817e-310cc2644cd8.png)
## Subscribe
![](https://user-images.githubusercontent.com/69349750/149328330-cebea5e3-70ac-4323-85fd-6861dfba4999.png)
## Unsubscribe
![](https://user-images.githubusercontent.com/69349750/149328463-6cc8a97c-7dca-4e19-a3ab-c85d45885fa0.png)

# Payload
## Connect
In functie de flagurile setate in Variable Header, Pauload-ul poate contine:
* Client Identifier
* Will Topic
* Will Message
* User Name
* Password
 
## Publish
Contine mesajul corespunzator topicului precedat de lungimea acestuia.
## Subscribe
![](https://user-images.githubusercontent.com/69349750/149329286-1e683d0b-dadd-4436-9677-0964f6be4915.png)
## Unsubscribe
![](https://user-images.githubusercontent.com/69349750/149329381-d277eea6-30ca-433c-a99c-1176e61a4c47.png)


