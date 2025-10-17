# Deliverables

## Deliverable 1

Script is [here.](https://github.com/morganconnors/SEC-335-215/blob/main/activity-3.1/scan-script.sh)  
<img width="249" height="196" alt="image" src="https://github.com/user-attachments/assets/38cc5daa-caad-4451-a49b-f4031583162f" />

## Deliverable 2 

I don't want to do it this way - my repo is public so I just download it. I don't want to login to my github on that VM; I could use deploy keys but there is no copy paste/easy way to transfer the keys to the VM without logging in. I do script dev on a different machine, `git push` and download it on the VMs via public repo. 

Script source code for deliverable 1 is found [here.](https://github.com/morganconnors/SEC-335-215/blob/main/activity-3.1/scan-script.sh)

Source code image is:  
<img width="1208" height="856" alt="image" src="https://github.com/user-attachments/assets/49fb51ac-36c8-420b-9bbf-09bb433f5c8c" />

## Deliverable 3 

Script is found [here.](https://github.com/morganconnors/SEC-335-215/blob/main/activity-3.1/dns-script.sh)

Output:  
<img width="318" height="226" alt="image" src="https://github.com/user-attachments/assets/62a18c7a-a916-4434-95cc-6b852885f285" />

## Deliverable 4

Source code:  
<img width="2289" height="851" alt="image" src="https://github.com/user-attachments/assets/ebe249a4-5242-4837-97f8-938c98f5e18c" />

## Deliverable 5

I basically already do this in deliverable 1/2, but sure I can do it manually.

Part 1:   
```bash
nmap -Pn -oG dns-servers2.txt -p 53 --open 10.0.5.0/24
```
Screenshot:  
<img width="479" height="166" alt="image" src="https://github.com/user-attachments/assets/a36f64ab-4d2a-43ff-b377-23dfbdce833c" />

Part 2:  
```
cat dns-servers2.txt | awk '/open/{split($2,ip,"/"); print ip[1]":53"}'
```
Screenshot:  
<img width="543" height="69" alt="image" src="https://github.com/user-attachments/assets/3734d8c8-f8c0-4b4c-9929-c9a43b5229c7" />

## Deliverable 6

> Deliverable 6.  The following nmap command will use -sL (list targets) while specifying a dns server. See if you can do some magic with grep and cut or awk to produce output similar to the one below. Provide a screenshot showing your modified nmap run. Note, you may have different hosts listed as our target environment changes and grows over time.

```
nmap -sL 10.0.5.0/24 | awk '/Nmap scan report for/ && NF==6 {print $5, $6}'
```

<img width="821" height="69" alt="image" src="https://github.com/user-attachments/assets/958e329a-c303-4886-8be3-768c5f0a10b7" />

## Deliverable 7

> Deliverable 7. zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address. Provide a screenshot similar to the one below. Note, the screenshot below is not quite perfect as not every host has an IP address.

```
awk '/\sIN\sA\s/ && !/AAAA/ {print $1 "," $5}' zt.txt | sed 's/\.$//'
```

<img width="756" height="583" alt="image" src="https://github.com/user-attachments/assets/c3c50602-7068-498a-9f03-bec3cc768fc6" />

## Deliverable 8

> Deliverable 8. You've already uploaded source code, make sure that you create a page on dns enumeration and link to your uploaded shell scripts and also create content on the other interactive commands you used in this lab. Provide a link to this content page.

[DNS Enumeration](https://gitlab.morganconnors.dev/champlain-classes/sec-335/SEC-335/-/wikis/DNS-Enumeration)

## Deliverable 9

> Deliverable 9. Your chronological reflection should capture what you learned and wrote during this activity (you can link to things like your source code and your technical articles). Provide a link to your reflection entry.

[Good examples - zonetransfer.me](https://digi.ninja/projects/zonetransferme.php)

DNS enumeration is pretty useful for finding DNS entries and gathering information on targets. Using this with other recon to find domain names provides a pretty complete list of targets.
