Following table shows the API endpoints of the Policy Manager.
tng-policy-mngr supports its own swagger endpoint at [http://<ip_adress>/swagger-ui.html](http://pre-int-sp-ath.5gtango.eu:8081/swagger-ui.html)

| Action | HTTP Method | Endpoint |
| --------------- | ------- | -------------------------------------------- |
| GET a list of all Runtime policies | `GET` |`/api/v1`|
| GET a list of all Runtime policies matching a specific network service | `GET` |`/api/v1?ns_uuid={value}`|
| GET the number of all Runtime policies | `GET` |`/api/v1/counter`|
| Create a Runtime Policy | `POST` |`/api/v1`|
| GET a Runtime policy | `GET` |`/api/v1/{policy_uuid}`|
| Clone a Runtime policy | `GET` |`/api/v1/clone/{policy_uuid}`|
| Update a Runtime Policy | `PUT` |`/api/v1`|
| Delete a Runtime Policy | `DELETE` |`/api/v1/{policy_uuid}`|
| Activate a Runtime Policy | `GET` |`/api/v1/activate/{nsr_id}/{policy_uuid}`|
| Deactivate a Runtime Policy | `GET` |`/api/v1/deactivate/{nsr_id}`|
| Bind a Runtime Policy to an SLA | `PATCH` |`/api/v1/bind/{policy_uuid}`|
| Define a Runtime Policy as default | `PATCH` |`/api/v1/default/{policy_uuid}`|
| GET a list of all Recommended Actions | `GET` |`/api/v1/actions`|
| GET the number of all Recommended Actions | `GET` |`/api/v1/actions/counter`|
| Create the Placement Policy | `POST` |`/api/v1/placement`|
| GET the Placement policy | `GET` |`/api/v1/placement`|
| Pings to policy manager | `GET` |`/api/v1/pings`|

***

Sample runtime policy descriptors can be found at [[policy descriptor examples|https://github.com/sonata-nfv/tng-schema/tree/master/policy-descriptor/examples]] based at [[policy descriptor schema|https://github.com/sonata-nfv/tng-schema/blob/master/policy-descriptor/policy-schema.yml]]. Policy rules defined at policy descriptors are translated at drool rules. Following can be seen a drool rule example:
```
rule "highTranscodingRateRule"
when
    (
    $tot0 := java.lang.Double( $tot0 >=150 ) from accumulate(     
    $m0 := MonitoredComponent( name== "transcodingNode" && metric== "transcondingRate" ) over window:time(1m)from entry-point "MonitoringStream" ,
        average( $m0.getValue() )  ) and
    $tot1 := java.lang.Double( $tot1 >=3 ) from accumulate(     
    $m1 := MonitoredComponent( name== "transcodingNode" && metric== "queueSize" ) over window:time(1m)from entry-point "MonitoringStream" ,
        average( $m1.getValue() )  ) ) 
then
    insertLogical( new Action("pilotTranscodingService","transcodingNode",RuleActionType.COMPONENT_LIFECYCLE_MANAGEMENT,"2","infrastracture-start")); 

end
```
