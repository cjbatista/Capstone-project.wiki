> **At a glance:** the choices we made for the project and why. Reviewed with Dr. Mariam Khader on 10/22/26. How we test is on [Methodology](Methodology).

This page records the decisions CJ and Connor have agreed on for the AI Web Hunter project, along with the reasoning behind each one. The project direction was reviewed with faculty advisor Dr. Mariam Khader on 2026-10-22.

*Last updated: 2026-11-15*

## Application Under Test

The application is a small business website with user registration, a login system, a customer database, test payment handling, and transport encryption. The reasoning is that a small business owner commissioning a site would describe the features they want without stating any security requirements, because they would not know to do so. The application generated from this kind of prompt represents the realistic output a non-expert user would receive and deploy, and it is this output whose security the project evaluates.

## AI Tool

The application is generated with Claude Code, Anthropic's command-line coding tool, as stated in our Introduction and Methodology papers ([#53](https://github.com/cjbatista/Capstone-project/issues/53)). The exact model, programming language, and framework are fixed and recorded before the build begins.

## Attack Device

The project uses two devices: the Dell PowerEdge R740, and a secondary device that manages it and is also the device the attacks come from, as stated in our Methodology paper. Which device that is has not been recorded yet ([#81](https://github.com/cjbatista/Capstone-project/issues/81)).

## Number of Builds

The project tests a single build, generated from one realistic, non-security-focused prompt. A naive-versus-secure comparison was considered but set aside in favor of the single realistic build, which keeps the scope focused on the question of what a non-expert user actually receives.

## Deployment Policy

The application is deployed exactly as the tool produces it. The only changes permitted are those strictly required to make it run in the laboratory, such as ports, configuration values, environment variables, and dependencies. No change is made to the application logic, routing, database queries, authentication, or data handling. This boundary is stated explicitly so that the project cannot be accused of having accidentally repaired a weakness before testing it. The team documents every change, the AI model and version used, every prompt issued, and the number of generations, so that any vulnerability found can be attributed to the tool rather than to the researchers.

## Testing Approach

Testing is black-box only. The application is treated as opaque, with no review of its source code and no privileged or administrative access, which approximates the position of an external attacker. Where an attack itself exposes internal information, such as data returned by a successful injection, that information is treated as a legitimate finding because it was obtained through the attack rather than through inspection of the code.

## Tools

OWASP ZAP is the primary intercepting proxy, chosen over Burp Suite for consistency across the engagement. It is supported by Nmap, ffuf or gobuster, Nikto, testssl.sh or sslscan, sqlmap, bettercap or ettercap, and Wireshark. The engagement relies heavily on manual testing, with automated scanning used to direct that manual work rather than to replace it.

## Destructive Testing

Destructive testing is in scope. Because the laboratory is isolated and can be restored from snapshots, destructive outcomes such as deleting or corrupting data through an injection flaw, or crashing the application, are attempted, documented as findings, and then rolled back. Demonstrating that an outsider can destroy a small business's customer data is a significant result that this environment allows the team to produce safely.

## Offensive Network Forensics

For this project, offensive network forensics is defined as the capture and examination of network traffic in order to recover credentials, session tokens, or other sensitive data that the application failed to protect. The captures produced during the spoofing and interception attack are analyzed in Wireshark, and every item recovered in readable form is documented as evidence of inadequate protection of data in transit.

## Out of Scope

The following are excluded, each for a reason tied to the research question rather than to convenience:

- **Social engineering and phishing:** the project evaluates the security of the application's code, not the behavior of people.
- **Physical attacks:** the project evaluates the application itself, not the physical environment in which the hardware sits.
- **The Proxmox host and hypervisor:** the target of the research is the website, not the infrastructure that runs it.
- **Third-party platforms:** the AI provider used to generate the application and the real systems of any payment processor are not attacked, which is why payment testing uses sandbox or dummy card data only.
- **Denial-of-service testing through traffic flooding:** this measures availability under load rather than the integrity and security of the generated code.
