# InformationGathering
Information Gathering Techiques

# To perform information gathering techniques

# AIM:

To perform information gathering techniques using kali linux 

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:
Open terminal/browser and try execute necessary commands/use url to perform information gathering

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified for information gathering:

Footprinting is a part of the reconnaissance process which is used for gathering possible information about a target computer system or network.
http://www.whois.com/whois website to get detailed information about a domain name information including its owner, its registrar, date of registration, expiry, name server, owner's contact information, etc.

## OUTPUT:
<img width="900" height="448" alt="image" src="https://github.com/user-attachments/assets/cc9b2c61-bc2d-4130-8b6a-548c2da4b216" />


## Finding IP address:
ping command is available on Windows as well as on Linux OS. Following is the example to find out the IP address of facebook.com.
##output

<img width="440" height="342" alt="image" src="https://github.com/user-attachments/assets/3d52c1d3-bccf-4794-b115-9ef6e5b2ade3" />


## Finding Hosting Company
get further detail by using ip2location.com website.
##output

<img width="932" height="452" alt="image" src="https://github.com/user-attachments/assets/23f383a3-99de-42d4-87cd-e4b441699d12" />


## History of the website:
## output
https://web.archive.org/
<img width="902" height="436" alt="image" src="https://github.com/user-attachments/assets/a62b0a4a-0c8d-4e03-a1ef-645a6d1718a7" />


# Webserver Fingerprinting:

## Netcat:
sudo nc example.com 80
GET / HTTP/1.1
Host: example.com



## nmap:
###output
<img width="892" height="357" alt="image" src="https://github.com/user-attachments/assets/c7be26ec-1494-4f5f-8339-1c424ba91917" />


## Whatweb
### output

<img width="1427" height="425" alt="image" src="https://github.com/user-attachments/assets/83da6a06-d647-4365-b02e-ab59452fd6a9" />

## httprint
### output

<img width="932" height="405" alt="image" src="https://github.com/user-attachments/assets/06a5dded-89d2-4fc0-917d-5fff6818d744" />



# Tracing the Location
TCP Traceroute:
sudo traceroute -T www.google.com
## output

<img width="737" height="241" alt="image" src="https://github.com/user-attachments/assets/d829e8bb-2a07-4700-a325-e53d47b97a2a" />

## UDP Traceroute:
sudo traceroute -U www.google.com
## output

<img width="692" height="257" alt="image" src="https://github.com/user-attachments/assets/a67ed902-65cd-4e22-9dca-4e5da8444fa1" />



## ICMP Traceroute:
sudo traceroute  www.google.com
## output

<img width="783" height="252" alt="image" src="https://github.com/user-attachments/assets/020e212a-e661-494f-b6b8-1a48589ddba5" />






## RESULT:
The information gathering techniques tools/procedure were  identified successfully
