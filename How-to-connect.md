You need the following information:

* Your Wireguard public key **(has to be URL encoded!)**
* Your node number

Send HTTP GET Request to https://HOST/wg.cgi?key=YOUR_PUB_KEY&node=NODE_NUMBER

Answer:

```
{
"status":"STATUS",
"server":{"node":SERVER_NODE_NUMBER,"key":"SERVER_PUB_KEY"}
"client":{"node":YOUR_NODE_NUMBER,"key":"YOUR_PUB_KEY"}
}
```

Possible Status:
* `NotConfigured`: Wireguard is not configured on this server
* `NotRestricted`: All Wireguard connections will be accepted
* `Restricted`: No new Wireguard connections will be accepted
* `RequestAccepted`: Connection request accepted
* `RequestAlreadyRegistered`: Connection request not accepted, because node number already accepted
* `RequestFailed`: An error occurred while performing the request