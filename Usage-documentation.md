### Setup development environment
##### Prerequisites

* Sonata Service Platform local installation (recommended) or vpn connection to SP environment* 
* Docker >= 1.13
* Docker compose version 3

##### Build and run tng-policy-mngr
`docker-compose up --build -d`

```bash
$ todo
```

### CI Integration

All pull requests are automatically tested by Jenkins and will only be accepted if no test is broken.


## Run integration Tests
Runtime policy integration tests can be found at [[tng-tests|https://github.com/sonata-nfv/tng-tests]] sonata repository. Runtime policy lifecycle can be tested via the execution of [[policy lifecycle test|https://github.com/sonata-nfv/tng-tests/blob/master/tests/SP/SP.int.5/test_policy_lifecycle.sh]]

## License

This 5GTANGO component is published under Apache 2.0 license. Please see the LICENSE file for more details.

---
#### Lead Developers

The following lead developers are responsible for this repository and have admin rights. They can, for example, merge pull requests.

- Anastasios Zafeiropoulos ([@tzafeir ](https://github.com/azafeiropoulos))
- Eleni Fotopoulou ([@elfo](https://github.com/efotopoulou))

#### Feedback-Chanel

* Please use the GitHub issues to report bugs.
