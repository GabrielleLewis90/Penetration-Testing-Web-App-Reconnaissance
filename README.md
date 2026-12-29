Penetration Testing: Web Application Reconnaissance

This project demonstrates the reconnaissance and asset discovery phase of a penetration testing engagement, focusing on identifying an organisation's external attack surface. Using open-source intelligence (OSINT) and reconnaissance tools within Kali Linux, publicly available domain information, subdomains, and live web assets were identified, analysed, and organised to support further security assessments.

Table of Contents

Project Overview

Network Topology

Tools and Technologies

Procedure

Results and Findings

Author

Project Overview

The purpose of this project was to conduct an external reconnaissance and asset discovery assessment of an organisation's public-facing web infrastructure. The assessment was initiated following concerns about unusual network activity and potential exposure of sensitive systems and customer information.

The primary objectives were to:

Gather publicly available information about the target organisation and its primary domain.

Perform WHOIS lookups to identify domain registration, registrar, and name server information.

Conduct DNS enumeration and subdomain discovery to identify associated web assets.

Identify live URLs, web applications, and potentially exposed login portals.

Analyse HTTP response codes, IP addresses, and web server information.

Organise reconnaissance results to establish a clearer understanding of the organisation's external attack surface.

This exercise focused on passive and non-exploitative reconnaissance techniques to establish a foundation for further penetration testing activities.

Network Topology

The assessment was conducted using a Kali Linux virtual machine as the reconnaissance environment. Publicly available information about the target organisation's primary domain and associated web infrastructure was collected and analysed.
The assessment followed this general structure:

Attacker/Testing Environment: Kali Linux virtual machine.

Target: Organisation's publicly accessible primary domain and associated subdomains.

Information Sources: Google Search, Whois.com, DNS records, and publicly accessible web services.

Reconnaissance Tools: Assetfinder, Subfinder, httpx-toolkit, and jq.

Output: Identified subdomains, live URLs, HTTP response codes, IP addresses, and web server information.

Network Layout:
             Kali Linux VM
           (Reconnaissance)
                  |
                  |
       Public Internet / DNS
                  |
                  |
          Target Organisation
                  |
           Primary Domain
                  |
          Subdomain Discovery
                  |
        ---------------------
        |         |         |
     Web App   Web App   Other Web
      URLs      URLs      Services
        |         |         |
        ---------------------
                  |
           httpx-toolkit
                  |
          Reconnaissance Data
               (JSONL)
                  |
                  jq
                  |
          Organised Results

Note: The target organisation's domain, subdomain names, IP addresses, and other identifying information were redacted in the original report to protect sensitive information. Specific network IP addresses and internal infrastructure details were not provided.

Tools and Technologies

The following tools and technologies were used throughout the assessment:

Kali Linux: Linux-based penetration testing operating system used as the primary reconnaissance environment.

WHOIS: Used to retrieve publicly available domain registration, registrar, and name server information.

Google Search: Used to gather publicly available information about the target organisation and its web services.

Whois.com: Used to investigate domain registration details, including registration dates, expiration dates, and registrar information.

Assetfinder: Used to discover subdomains associated with the target organisation's primary domain.

Subfinder: Used for passive subdomain enumeration and asset discovery.

httpx-toolkit: Used to probe discovered URLs and identify HTTP response codes, IP addresses, and web server information.

jq: Used to process, filter, sort, and organise JSON reconnaissance results into readable output files.

Procedure

The project was completed through the following reconnaissance and asset discovery steps:

Initial Information Gathering

Used Google Search to identify publicly available information about the target organisation.

Used WHOIS and Whois.com to investigate the primary domain.

Collected information about domain registration dates, expiration dates, last updates, name servers, registrar details, and publicly available contact information.

Redacted sensitive information from screenshots to maintain the organisation's privacy.

Subdomain Discovery

Opened the Kali Linux terminal and created a dedicated directory to store reconnaissance results.

Used Assetfinder to identify subdomains associated with the target domain.

Used Subfinder to perform additional passive subdomain enumeration.

Combined and processed the results to remove duplicates and organise the discovered subdomains.

Saved the results in all_subdomains.txt.

Live URL Identification

Used httpx-toolkit to probe the discovered URLs and identify accessible web services.

Collected information including HTTP response codes, IP addresses, and web server details.

Stored the collected reconnaissance data in recon.jsonl.

Reconnaissance Data Processing

Used jq to extract and organise relevant information from recon.jsonl.

Generated live_urls.txt to list discovered live URLs.

Created recon_summary.tsv to organise URLs, HTTP response codes, and web server information.

Filtered URLs returning HTTP 401 and 403 responses and saved them in restricted_urls.txt.

Identified URLs returning HTTP 500–599 responses and saved them in server_errors.txt.

Extracted redirect information from HTTP 300–399 responses and saved it in redirects.tsv.

Results Review and Analysis

Reviewed the generated output files to examine the discovered web assets.

Analysed HTTP response codes to distinguish accessible resources, restricted URLs, redirects, and server errors.

Examined the identified web server information to develop a clearer understanding of the organisation's external attack surface.

Results and Findings

The reconnaissance and asset discovery exercise successfully identified publicly accessible information and associated web assets belonging to the target organisation.
The following findings were recorded:

Domain Information: WHOIS investigation identified the domain's registration date, expiration date, last update, registrar, name servers, and publicly available contact information.

Organisational Information: Google Search provided additional information about the target company's services, operations, and publicly accessible web applications.

Subdomain Discovery: Assetfinder and Subfinder were used to identify and compile 14 subdomains/live URLs associated with the organisation's primary domain.

Live URL Identification: httpx-toolkit was used to probe the discovered URLs and collect HTTP response codes, IP addresses, and web server details.

HTTP Response Analysis: The discovered URLs were categorised according to their HTTP response codes, including:

200 – Successful HTTP responses.

302 – Redirect responses.

401 and 403 – Restricted or unauthorised access responses.

500–599 – Server error responses.

Data Organisation: jq was used to filter, sort, and organise the reconnaissance results into separate text and TSV files for easier analysis.

The assessment demonstrated how publicly available information and exposed web assets can contribute to an organisation's external attack surface. Although no vulnerabilities were exploited during this exercise, the findings established a foundation for further vulnerability scanning, security testing, and risk assessment.

Author

Gabrielle Lewis

Location: Trinidad and Tobago

Field: Information Technology | Networking | Cybersecurity

Career Goal: Penetration Tester

Current Learning: Network Security, SOC Analysis, Threat Intelligence, Penetration Testing.

Tools: Kali Linux, Wireshark, Cisco Packet Tracer, Wazuh, Ubuntu, BurpSuite, Nessus and pfSense.
GitHub: https://github.com/GabrielleLewis90
LinkedIn: https://www.linkedin.com/in/gabrielle-lewis-b3246a76/
