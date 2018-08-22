## Instances for Testing

| URI | Server | Owner | Server Mode | Authentication Protocols | Linked Issue Numbers | Interop Test Status  | WebACL  |  Pod Description |
| ------------- | -------|---|---------|-------------|-------------|-------------|-------------|-----|
| https://kidehen2.solid.openlinksw.com:8444/public/  | OpenLink Solid Server 4.0.15.x |  @kidehen  |  OIDC  | WebID-OIDC, WebID-TLS, WebID-TLS+Delegation | [oidc-auth-manager Issue 20](https://github.com/solid/oidc-auth-manager/issues/20), [solid-auth-client PR 46](https://github.com/solid/solid-auth-client/pull/46), [oidc-op PR 7](https://github.com/solid/oidc-op/pull/7)   |  Pass   | https://kidehen2.openlinksw.com:8444/public/rww-crew-acl.ttl  |    |
| https://kidehen7.solid.openlinksw.com:8444/public/  | OpenLink Solid Server 4.0.15.x  |  @kidehen  |  OIDC  | WebID-OIDC, WebID-TLS, WebID-TLS+Delegation | [oidc-auth-manager Issue 20](https://github.com/solid/oidc-auth-manager/issues/20), [solid-auth-client PR 46](https://github.com/solid/solid-auth-client/pull/46), [oidc-op PR 7](https://github.com/solid/oidc-op/pull/7)   |  Pass   | https://kidehen2.openlinksw.com:8444/public/rww-crew-acl.ttl  |    |
| https://melvin.solid.live/public/RWWCrew/ | NSS 4.0.14  |  @melvincarvalho  |  OIDC  |  ?  |    |    |    |    |
| https://drive.verborgh.org/public/RWWCrewQA/ | NSS 4.0.8 | @RubenVerborgh |  OIDC  |  ?  |    |  Pass  |    |     |
| https://ruben-just-works.solid.community/ | NSS 4.0.8 | @RubenVerborgh |  OIDC  |  ?  |    |    |     |    |
| https://justin.janeirodigital.exchange/RWWCrew/ | NSS 4.0.8 | @justinwb |  OIDC  |  ?  |    |    |    |    |
| https://solid.turnguard.com:8444/public/ | NSS 4.0.5 | @turnguard_twitter |  OIDC  |  ?  |    |  ?  | https://solid.turnguard.com:8444/public/pods#pod |    |
| https://timbl.com/timbl/Public/Test/2018/RWWCrew%20only/ | NSS | @timbl |  OIDC  |  ?  |    |    |    |    |

## ACL details

The ACL described below has been used to enable read-write access on the pods above for the group of developers (the `#RWWCrew`) listed in the ACL. You can request addition of your WebID, to participate in this interop effort.

``` turtle
@prefix   acl:  <http://www.w3.org/ns/auth/acl#> .
@prefix  foaf:  <http://xmlns.com/foaf/0.1/> .

# The owner has all permissions
<#owner>
    a                  acl:Authorization ;
    acl:agent          <../profile/card#me> ;   # PUT YOUR OWN WEBID HERE
    acl:accessTo       <./> ;
    acl:defaultForNew  <./> ;
    acl:mode           acl:Read , 
                       acl:Write , 
                       acl:Control .

# The public has read permissions
<#public>
    a                  acl:Authorization ;
    acl:agentClass     foaf:Agent ;
    acl:accessTo       <./> ;
    acl:defaultForNew  <./> ;
    acl:mode           acl:Read .

# The RWWCrew has read/write permissions
<#RWWCrew>
    a                  acl:Authorization;
    acl:agent          <https://ldp.turnguard.com/turnguard#me> ,
                       <https://www.w3.org/People/Berners-Lee/card#i> ,
                       <https://melvincarvalho.com/#me> ,
                       <https://melvin.solid.live/profile/card#me> ,
                       <https://ruben.verborgh.org/profile/#me> ,
                       <https://ruben-just-works.solid.community/profile/card#me> ,
                       <https://id.myopenlink.net/DAV/home/KingsleyUyiIdehen/Public/kingsley.ttl#this> ,
                       <https://kingsley.idehen.net/public_home/kidehen/profile.ttl#i> ,
                       <https://kidehen5.solid.openlinksw.com:8444/profile/card#me> ,
                       <https://kidehen6.solid.openlinksw.com:8443/profile/card#me> ,
                       <https://kidehen7.solid.openlinksw.com:8444/profile/card#me> ,
                       <https://kidehen8.solid.openlinksw.com:8444/profile/card#me>,
                       <http://id.myopenlink.net/DAV/home/smalinin/YouID/Sergey_Malinin_Fb/profile.ttl#identity> ,
                       <https://id.myopenlink.net/DAV/home/KingsleyUyiIdehen/Public/software-agent.ttl#i> ,
                       <https://justin.janeirodigital.exchange/profile/card#me> , 
                       <http://csarven.ca/#i> ;
    acl:accessTo       <./> ;
    acl:defaultForNew  <./> ;
    acl:mode           acl:Read , 
                       acl:Write .
```

### Turtle files containing the above 
* [acl](https://kidehen7.solid.openlinksw.com:8444/public/Notes/rww-crew-acl.ttl)
* [foaf group](https://kidehen7.solid.openlinksw.com:8444/public/Notes/rww-crew-group.ttl)


## Testing involves...

_**Note:** An account on a TLS-only-mode server will **not** enable log in for an OIDC-mode server._

- logging in with WebID-TLS
  * creating a meetulator
    * creating a chat in the meetulator
    * adding to the chat you created
  * adding to a chat someone else made

- logging in with WebID-OIDC
  * creating a meetulator
    * creating a chat in the meetulator
    * adding to the chat
  * adding to a chat someone else made
