
| URI  | Owner |  server | server mode | Linked issue numbers | Interop Test Status  |
| ------------- | -------|---|---------|-------------|-------------|
| https://kidehen6.solid.openlinksw.com:8443/public/  | @kidehen  | NSS | TLS |    | Pass  |
| https://kidehen7.solid.openlinksw.com:8444/public/  | @kidehen  | NSS | OIDC |    |   |
| https://solid.turnguard.com:8440/public/ | @turnguard_twitter | NSS | TLS |    | Pass  |
| https://drive.verborgh.org/public/RWWCrewQA/ | @RubenVerborgh | NSS | TLS |    | Pass  | 
| https://ruben-just-works.solid.community/ | @RubenVerborgh | NSS | OIDC |    |   | 
| https://timbl.com/timbl/Public/Test/2018/RWWCrew%20only/ | @timbl | NSS | OIDC |    |   |
| https://melvin.solid.live/public/RWWCrew/ | @melvincarvalho | NSS | OIDC |    |    |


These pods have read-write access for the group of developers

Testing them involves
- logging in with WebID-TLS
  * creating a meetulator
  *   creating a chat in the meetulator
  *   adding to the chat

- logging in with WebID-OIDC
  *   creating a meetulator
  *   creating a chat in the meetulator
  *   adding to the chat

- logging in with WebID-TLS
  *   adding to the chat someone else made

- logging in with WebID-OIDC
  *   adding to the chat someone else made

