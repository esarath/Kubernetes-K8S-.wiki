Ingress is incredibly important in Kubernetes.

It happily allows external traffic reach your Pods.

In the diagram below: Need to hold due to some restriction.

- We define an Ingress resource named ingressss.
- For the /blue path, requests are sent to blue service on port 8080.
- For the /green path, requests are sent to green service on port 9090.
- Traffic is further load balanced to different Pods in the respective service.


How does Ingress help?

• It controls the traffic flow.
• Distributes traffic across Pods.
• Helps in securing your application.

Read Kubernetes official doc to learn more.


If this is useful, please follow me on GitHub.