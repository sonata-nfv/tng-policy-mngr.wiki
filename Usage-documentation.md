### CI Integration

All pull requests are automatically tested by Jenkins and will only be accepted if no test is broken.


### Run integration Tests
Runtime policy integration tests can be found at [[tng-tests|https://github.com/sonata-nfv/tng-tests]] sonata repository. Runtime policy lifecycle can be tested via the execution of
* [[policy lifecycle test upon k8s |https://github.com/sonata-nfv/tng-tests/tree/master/tests/SP/test_service_reconfiguration_k8s]]
* [[policy lifecycle test upon openstack |https://github.com/sonata-nfv/tng-tests/tree/master/tests/SP/test_service_reconfiguration_os]]

### Setup development environment
#####  Built With (Dependencies)

* Sonata Service Platform local installation (recommended) or vpn connection to SP environment 
* [Docker >= 1.13](https://www.docker.com/)
* [Docker compose version 3](https://docs.docker.com/compose/)
* [Java version 1.8](https://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html) - The programming language used
* [Maven](https://maven.apache.org/) - Dependency Management
* [Drools version 7.7.0](https://www.drools.org/) - Business Rules Management System (BRMS) solution used so as to enforce policies
* [Spring boot Framework 2.0.3 RELEASE](https://spring.io/projects/spring-boot) - Used application framework
##### Build and run tng-policy-mngr
```bash
docker-compose up --build -d
```

## License

This 5GTANGO component is published under Apache 2.0 license. Please see the LICENSE file for more details.

---
#### Lead Developers

The following lead developers are responsible for this repository and have admin rights. They can, for example, merge pull requests.

- Eleni Fotopoulou ([@elfo](https://github.com/efotopoulou))
- Anastasios Zafeiropoulos ([@tzafeir ](https://github.com/azafeiropoulos))


### Feedback-Chanel

* Please use the GitHub issues to report bugs.
