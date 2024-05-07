 ## What is k6?
>
> Grafana k6 is an open-source load testing tool that makes performance testing easy and productive for engineering teams. k6 is free, developer-centric, and extensible. Using k6, you can test the reliability and performance of your systems and catch performance regressions and problems earlier. k6 will help you to build resilient and performant applications that scale. k6 is developed by Grafana Labs and the community.

 ## Key features
>
> k6 is packed with features, which you can learn all about in the documentation. Key features include:
>
> - CLI tool with developer-friendly APIs.
> - Scripting in JavaScript ES2015/ES6 - with support for local and remote modules.
> - Checks and Thresholds - for goal-oriented, automation-friendly load testing.


## Use cases
>k6 users are typically Developers, QA Engineers, SDETs, and SREs. They use k6 for testing the performance and reliability of APIs, microservices, and >websites. Common k6 use cases are:
>
>**Load testing**
>k6 is optimized for minimal resource consumption and designed for running high load tests ([spike](https://k6.io/docs/test-types/spike-testing/),>[stress](https://k6.io/docs/test-types/stress-testing/), [soak tests](https://k6.io/docs/test-types/soak-testing/)) .
>
>**Browser testing**
>Through [k6 browser](https://k6.io/docs/using-k6-browser/overview/), you can run browser-based performance testing and catch issues related to browsers >only which can be skipped entirely from the protocol level.
>
>**Chaos and resilience testing**
>You can use k6 to simulate traffic as part of your chaos experiments, trigger them from your k6 tests or inject different types of faults in Kubernetes >with [xk6-disruptor](https://k6.io/docs/javascript-api/xk6-disruptor/).
>
>**Performance and synthetic monitoring**
>With k6, you can automate and schedule to trigger tests very frequently with a small load to continuously validate the performance and availability of >your production environment.


## Installation
>k6 has packages for Linux, Mac, and Windows. Alternatively, you can use a Docker container or a standalone binary.
>
>**Debian/Ubuntu**
>```bash
>sudo gpg -k
>sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys >C5AD17C747E3415A3642D57D77C6C491D6AC1D69
>echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
>sudo apt-get update
>sudo apt-get install k6
>```
>
>**MacOS**
>
>```
>brew install k6
>```
>
>**Windows**
>```
>winget install k6 --source winget
>```
>
>**Docker**
>```
>docker pull grafana/k6
>```


## Running k6
>
>**Run local tests**
>Create and initialize a new script by running the following command:
>```
>k6 new
>```
>or
>```
>k6 new my-test.js
>```
>This command creates a new script file named script.js in the current directory. You can also specify a different file name as an argument to the k6 new command, for example k6 new my-test.js.
>
>**Run k6 with the following command:**
>```
>k6 run script.js
>```
>
>**Add VUs**
>
>Now run a load test with more than one virtual user and a longer duration:
>```
>k6 run --vus 10 --duration 30s script.js
>```
>
>**Set options**
>nstead of typing --vus 10 and --duration 30s each time you run the script, you can set the options in your Script.js file
>```
>import http from 'k6/http';
>import { sleep } from 'k6';
>export const options = {
>  vus: 10,
>  duration: '30s',
>};
>export default function () {
>  http.get('http://test.k6.io');
>  sleep(1);
>}
>```
>
>
>**Execution modes**
>
>**Local**
>the test execution happens entirely on a single machine, container, or CI server.
>```
>k6 run script.js
>```
>
>**Cloud**
>the test runs on [k6 Cloud](https://k6.io/docs/cloud/creating-and-running-a-test/cloud-tests-from-the-cli/) or [Grafana Cloud k6](https://grafana.com/docs/grafana-cloud/k6/get-started/run-cloud-tests-from-the-cli/)
>```
>k6 cloud script.js
>```

