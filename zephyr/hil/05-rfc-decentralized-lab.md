# RFC: Enabling Hardware In the Loop CI - Decentralized

## Problem Description

This problem description assumes that [lab-space](03-lab-space.md) has been
decided to use the `Decentralized Lab` model. The final question toward
enabling Hardware In the Loop (HIL) testing is how should the Zephyr project
communicate the point in time for testing to begin within external test labs? 

## Proposed Change (Summary)

The Zephyr project has selected to allow the project contributors to define
their own labs. In exchange the Zephyr project will provide a location for
test results uploading, and a notification system on what hash to being testing
and what level of testing to conduct.

There appear to be two routes available to make the notification happen.

1 - Have the project contributors monitor the ElasticSearch for the creation of
    a new index record that will contain the hash value to begin their own testing.
    (Polling Method)

2 - Have the project host a GitHub Application that project contributors will
    register a web callback with. The GitHub Application will signal to all
    registered callbacks the hash to begin their testing with. (Push Method)

## Proposed Change (Detail)

Both of these detailed methods are currently untested and unproven. The
proposal is based purely on research into means which can make the selected
option happen. Alternative proposed methods are welcomed.

In both cases, the project contributors will be responsible for:

- Pulling the hash requested
- Determining which tests are to be run on the platforms they are providing
  support for
- Building and running the identified tests
- Uploading the results to Zephyr's ElasticSearch

In both cases the Zephyr CI will create the ElasticSearch index for test results
to be uploaded to. The indexes will come in varying flavors as defined by the
Zephyr Testing Working Group's testsuite-schema. Depending upon the CI action
needed, the Zephyr CI will create the indexed tag as needed


The ElasticSearch indexes would follow a pattern based upon the required
testing by the project:

```
zephyr-twister-smoke-<commit_hash>
zephyr-twister-unit-<commit_hash>
zephyr-twister-integration-<commit_hash>
zephyr-twister-acceptance-<commit_hash>
zephyr-twister-system-<commit_hash>
zephyr-twister-regression-<commit_hash>
```

### Polling Method

In this method, the creation of an ElasticSearch index will be used as the
signaling marker for project contributors to begin their own testing.

Due to ElasticSearch not supporting a callback mechanism, downstream project
contributors will need to regularly poll the ElasticSearch system for updates.
This allows project contributors to utilize whatever infrastructure they wish
to be notified when to start. For example a simple `curl` query via a crontab
could work:

```bash
export ES_USER="elasticsearch user name"
export ES_PASS="elasticsearch password"
curl -s -u "$ES_USER:$ES_PASS" \
  "https://<zephyr-es-host>/_cat/indices/zephyr-twister-smoke-*?h=index,creation.date&format=json"
```

This will require project contributors to have access to the ElasticSearch
service. It is the RFC author's opinion that this will be needed also for the
upload of the test artifacts once their testing is complete.

#### Open Questions

This method does put additional load on the Zephyr hosted ElasticSearch
services. Depending upon the number of project contributors, this may prove to
be unsustainable.

It is not clear how many ElasticSearch users the Zephyr project can allocate.

It is not clear if ElasticSearch can work with a scoped API key of some kind.

Given this is a polling method, does it matter if the results arrive staggered?
For example, some may start a minute after the index is created, while others
may not start for 15 minutes or half
a day.

### Push Method

In this method, the creation and hosting of a custom GitHub Application will be
used to provide a mechanism web callback methods for project contributors to
register for notifications.

This would require project contributors to open up their firewall to recieve a
web POST of a JSON payload to share the minimal amount of details of what is to
be done. The HTTPS POST callback can add an HMAC to prove it originated from
the Zephyr project.

This would allow the project contributors to be notified almost immediately upon
the need for the type of testing, removing one of the challenges for the polling
method.

The JSON payload would be kept simple.  For example:

```json
{
  "zephyr_hash": "a1b2c3d4e5f6",
  "test_type": "smoke",
  "es_index": "zephyr-twister-"
}
```

The field of `test_type` would be used to help determine the level of testing
needed for project contributors.

The idea here is the full `es_index` can be created by combining `es_index +
test_type + zephyr_hash` removing the need to search the ElasticSearch for the
index to submit to.

#### Open Questions

It is not clear if project contributors will be happy to open a port in
their firewall to support this kind of notification.

The GitHub Application will need to be hosted by the Zephyr project somewhere.
