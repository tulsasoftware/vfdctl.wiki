# V1 Messages
## Command Messages
### registerWriteMsg
{
"value" : 20 //uint16
}

#V2 Messages
## Command Messages
### coilWriteMsgV1
{
"value" : 20 //uint16
"contentType":"coilWriteMsgV1", //required
"sessionId":"session-820923084792", //requestor supplied, not guaranteed unique
"resTopic":"cmd/security/app1/res" //where to send results
}

### registerWriteMsgV1
{
"value" : true //boolean
"contentType":"registerWriteMsgV1", //required
"sessionId":"session-820923084792", //requestor supplied, not guaranteed unique
"resTopic":"cmd/security/app1/res" //where to send results
}
