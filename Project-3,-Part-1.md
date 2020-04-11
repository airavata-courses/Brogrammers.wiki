## Problem statement
Currently, though our application is deployed on a Kubernetes cluster, which provides in-built capabilities to handle load balancing, we do experience unexpected failures. While developing our microservice architecture and debugging relevant issues we observed that the majority of our time was spent localizing or understanding a problem rather than actually fixing it. Plain Vanilla cluster implementation makes it difficult to troubleshoot Slow/No response and of Services which drove us to dive deeper into Service Mesh implementation on top of Kubernetes.

## Proposed solution
To address our concerns, service Mesh comes to the rescue. It handles this complexity by dividing the application into Control Plane and Data Plane. Instead building the necessary functionalities like logging, routing, configuration etc. into every microservice, we centralize it in a component - ‘service proxy’

## Implementation plan

* A service mesh can systematically track and correlate communication. Depending on which service mesh serves our purpose the most, we pick one (Istio, Linkerd) since each have their own capabilities. Our pick would be the one that can systematically track and correlate communications between various services in a way that they can be tracked and charted. 

* Istio provides a built-in feature for visualizing request flows so you can zero in on performance bottlenecks, and quickly narrow down where to look when something is not performing well. 

* For testing it is important to test not only the performance in terms of requests per second but also against an increasing number of concurrent connections, since in the real world, high throughput traffic comes from multiple clients. 
