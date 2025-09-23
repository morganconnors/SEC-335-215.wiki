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

