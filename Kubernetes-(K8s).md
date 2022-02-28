Kubernetes, also known as K8s, is an open source system for managing containerized applications across multiple hosts. It provides basic mechanisms for deployment, maintenance, and scaling of applications.

Kubernetes builds upon a decade and a half of experience at Google running production workloads at scale using a system called Borg, combined with best-of-breed ideas and practices from the community.

Kubernetes is hosted by the Cloud Native Computing Foundation (CNCF). If your company wants to help shape the evolution of technologies that are container-packaged, dynamically scheduled, and microservices-oriented, consider joining the CNCF. For details about who's involved and how Kubernetes plays a role, read the CNCF announcement.


# What is Locust?

Locust is an easy-to-use, distributed, user load testing tool. Intended for load testing web sites (or other systems) and figuring out how many concurrent users a system can handle.

Why Locust?

Load testing is hard to do on small projects - Locust makes it way easier, and it's written for Python 2.7, which you already have on your machine (you don't have to mess around with the JDK). Not currently python 3 compatible (🐍 3️⃣ 👎)
Loose coupling of testing infrastructure with codebases (one set of tests can be used against multiple web services)
Equally good for testing HTTP and systems based on other protocols (example), although Locust gives you more code for HTTP out of the box, but its measurement protocol is generic. All you have to do is implement the Locust interface, and you can use it to measure anything. That's pretty cool.
POPO Philosophy. Very little procedural code, and minimal boilerplate. Everything is a Python class or Dict.
Very scalable - can run in a local mode on your machine or distributed mode with an arbitrary number of master and slave servers.
Efficient CLI or pretty Web UI for interpreting results. Take your pick.

Why NOT Locust?

Locust is not a replacement for unit and integration testing. It doesn't do much to help you trace errors beyond logging the HTTP response statuses and any messages in the body. It's a specialist tool.
Can be frustrating to implement complex API scenarios because there's little abstraction over the HTTP calls themselves in Locust's native interface.
Much better at testing RESTful than stateful APIs (you're not writing stateful APIs, right? It's 2016.).


Explanation:

--host - the domain to receive the locust traffic. You can also define this directly in your HttpLocust class, although this flag will still override it.

--clients - the number of concurrent clients to use (one of the knobs you can use to control the volume of traffic in your test) - this setting is more important in distributed tests than local tests, and will affect the peak attack rate of the swarm.

--hatch-rate= - the number of Locusts to hatch per second (remember that a locust isn't necessarily executed when it hatches immediately - the min_wait and max_wait parameters control how long it will wait to execute its request.

--num-requests= - the total number of requests to execute. An estimate for the duration of the attack can be derived as (hatch-rate / num-requests) + max_wait seconds.

