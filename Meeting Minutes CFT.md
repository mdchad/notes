# 
```mermaid
flowchart LR
  subgraph OUT["Outgoing SFTP from RTMS"]
    direction LR
    RTMS[(RTMS_App)] -->|FW| SVR01A[NPCMSFTPSVR01]
    SVR01A --> SVRI01A[NPCMSFTPSVRI01]
    SVRI01A -->|FW| CFT_A[CFT]
  end

  subgraph IN_SFTP["Incoming SFTP from CFT"]
    direction LR
    CFT_B[CFT] -->|FW| SVRI01B[NPCMSFTPSVRI01]
    SVRI01B --> SVR01B[NPCMSFTPSVR01]
    SVR01B -->|FW| APP_B[(NPMAVAPPI14)]
  end

  subgraph IN_HTTPS["Incoming HTTPS from Webhook"]
    direction LR
    CFT_C[CFT] --> APIM([Central APIM])
    APIM --> AGW{{Application Gateway}}
    AGW --> APP_C[(NPMAVAPPI14)]
  end
```



- how can we check the webhook
- somebody uploads to cft/sftp server, webhook will be triggered
- the cft service willl send webhook request to rtms app
- are we able to communicate directly to cft to connect?
- we use APIM
- email send credentials and configure apim
- are we able to download from cft?
- schedule frequency so that we can download


- we need to use application gateway, for APIM
- connect APIM to application gateway

- we have credentials access to cft/sftp
- incoming cft will deposit to internet sftp server
- quarterly synchronisation
- we also have manual trigger
- that can upload anytime
- in the chat here:

```
### For SFTP Outgoing
- Require credential to access the Intranet SFTP to upload the file from Application
- Intranet SFTP to Internet SFTP File Transfer and provide the frequency
- Internet SFTP to CFTP SFTP File Upload
- Firewall Whitelist Request for the CFT SFTP Outgoing
 
### For SFTP Incoming
- Firewall Whitelist for the CFT SFTP Incoming
- Need to provide Credential to CFT to deposit the file
- Internet SFTP will transfer the file deposit by the CFT to the Intranet SFTP Server
- Application will fetch the data from Intranet SFTP

### For the Webhook
- Whitelist CFT Incoming HTTPS to Central APIM
- APIM Configuration Parameters
- NSG Whitelist between APIM and RTMS Application Gateway
```


- boon koi will handle the credentials
- firewall/whitelist will handle by maung
- is this apim instance will be common subscription?
- yes it is
- require 2, one nssr for sftp, one for the webhook
- cft will be same account for prod/uat
- same server for cft
- ronnie will assign the sftp


first create this instance
please create this api
