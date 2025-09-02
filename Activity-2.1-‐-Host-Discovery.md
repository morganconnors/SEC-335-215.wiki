# Deliverables

## Deliverable 1

<img width="1351" height="720" alt="image" src="https://github.com/user-attachments/assets/02c4d6fc-8da4-4c27-8aed-c086887b1aa4" />

## Deliverable 2

Source code ([link](https://github.com/morganconnors/SEC-335-215/blob/main/activity-2.1/script.sh)):  
<img width="851" height="385" alt="image" src="https://github.com/user-attachments/assets/b7582b9f-afd8-4bf7-8e01-443e4719b5bb" />

`cat sweep.txt`:  
<img width="612" height="257" alt="image" src="https://github.com/user-attachments/assets/bf9c0ae4-1019-4a84-b56e-63863ac1baef" />

## Deliverable 3

fping one liner:
```
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt
```

Output:  
<img width="642" height="319" alt="image" src="https://github.com/user-attachments/assets/b29edb34-a197-4b79-aacd-5da216c4c375" />

## Deliverable 4

nmap scan:  
<img width="681" height="212" alt="image" src="https://github.com/user-attachments/assets/9a0720d5-0989-4509-a5a7-c4befb3231c7" />

Wireshark output:  
<img width="1357" height="298" alt="image" src="https://github.com/user-attachments/assets/5416514f-f123-45a8-b429-6122c0424cbb" />

## Deliverable 5

nmap's `-sn` flag is just a ping scan, which does the same thing as my script above. It still uses ICMP and the only notable difference is that nmap sends a timestamp request packet where fping and ping do not.

## Deliverable 6

One liner:  
```
nmap -sn 10.0.5.2-50 | grep "Nmap scan report" | awk '{print $5}' > sweep3.txt
```

`cat sweep3.txt`:  
<img width="1272" height="463" alt="image" src="https://github.com/user-attachments/assets/d0ee58a9-c7ac-4c2a-9cf8-8f8e00d8caba" />

## Deliverable 7

This wiki page

## Deliverable 8

Outputting junk to /dev/null is handy; ex: `>/dev/null` or `2>/dev/null`. 1> = stdout and 2> stderr. I didn't know `fping` existed, neat tool but I don't know if I'll remember it without looking at this wiki again.