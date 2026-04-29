Cloud computing is a complex topic, but it is built on top of the same core technologies as traditional on-premises. For example, AWS often shares insights into its internal architecture where familiar concepts like TCP/IP and Linux play a key role. There is even a saying that "the cloud is just someone else's computer". This is why we must know that the clouds are not invulnerable and, just like our computer, are at risk of attacks. Security of the cloud provider's internal infrastructure is often called **Security of the cloud**:

![security_cloud](images/security_of_cloud.png)

## Risk of Cloud Vulnerabilities
Biggest clouds are built with security in mind, and it's extremely rare to see them getting breached. However, it's still possible, and when they occur, attackers often target the provider's largest customers. Treat this as a form of supply chain risk. Don't blindly trust the cloud provider, but apply the same defensive principles: segment the network, analyze login activity, and monitor endpoint behavior.

For less popular cloud services, the chance of compromise is much higher. There were many cases where a breach of a local IaaS provider resulted in the deployment of malware on all hosted VMs, or where a breach of SaaS lead to the exposure of sensitive data. This is why we should carefully choose our cloud vendor and decide what to entrust them with.

![ifBreached](images/ifcloudbreach.png)

## Risk of Poor Cloud Visibility
The risks associated with cloud breaches are amplified by the fact that, as an end user, we have no visibility into the cloud provider's internal environment. For exsample, between August 8 and August 18 2025, adversaries used stolen Salesloft (SaaS) OAuth tokens to exfiltrate data from certain SaaS customers' tenants. As an end user, we can't detect it, as the malicious activity occured entirely within SaaS infrastructure.

No matter how mature our SOC is, using cloud services means entrusting our data to third-party vendors, who will never provide their internal security logs upon request. This is especially criticial to maintain control over SaaS usage. Other departments may unknowingly upload sensitive data to untrusted SaaS applications, creating shadow IT risks that can later lead to unexpected breaches.

## Incidents of the Cloud

|Cloud Provider|Security Incident|Potential Impact|
|--------------|-----------------|----------------|
|Okta (SaaS)| In 2023, the threat actor [had gained access](https://thehackernews.com/2023/10/oktas-support-system-breach-exposes.html) to the Okta support case management system, containing the customers' HAR files with Okta session tokens.|The attacjers stealthily log in to the Okta tenants of the impacted customers.|
|BeyondTrust (SaaS)|In 2024, the threat actors [had compromised](https://thehackernews.com/2025/02/beyondtrust-zero-day-breach-exposes-17.html) some of its Remote Support Saas instances that were used to provide remote access services to 17 customers.|The attackers gain stealthy Remote Support access to the impacted BeyondTrust customers.|
|Google Cloud (IaaS)|In 2025, a [minor vulnerability](https://thehackernews.com/2025/04/google-fixed-cloud-run-vulnerability.html) in GCP Cloud Run allowed unauthorized access to the victims' container images.|The attacker accesses restricted container images or injects malicious code there.|
---

## Completed Tasks

![completed](images/tasks2.png)
