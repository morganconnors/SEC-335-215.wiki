# Deliverables 

## Deliverable 1
> Display the Login name and password for arbitrary user

<img width="1166" height="415" alt="image" src="https://github.com/user-attachments/assets/ed444baa-617c-40fd-9aa4-7ee4ec297633" />

## Deliverable 2
> Error condition when number of columns are exceeded

<img width="1793" height="400" alt="image" src="https://github.com/user-attachments/assets/a1e0271f-4816-433f-b445-995b097dc41f" />

## Deliverable 3
> A Union select that displays your own value for login name and password

I think this is what is asked for? I basically pull my own user info even though it displays regardless.

<img width="1540" height="402" alt="image" src="https://github.com/user-attachments/assets/62f826d3-264b-41f3-946a-30e0580af293" />

## Deliverable 4
> Another union that displays the mysql user and database

In this case, root@localhost is the user and security is the database.  

<img width="1490" height="392" alt="image" src="https://github.com/user-attachments/assets/8731d899-9a9e-4d23-9d7e-afa75fac2f99" />

## Deliverable 5
> A union that dumps all the tables in the current database

uagents,users,emails,referers  

<img width="1785" height="406" alt="image" src="https://github.com/user-attachments/assets/42ee9458-04b0-4c15-a33b-2bd2b131916c" />

## Deliverable 6
> A union that dumps all the usernames and passwords

used `0x3a` for easier formatting

<img width="1790" height="478" alt="image" src="https://github.com/user-attachments/assets/52649e7a-d97b-4e67-a225-44a61b50b799" />

## Deliverable 7
> Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1 
> - Run this using Medium Difficulty and Intermediate Enumeration.
> - Figure out how to dump the contents of the users table in the security database.
> - Provide a screenshot showing the results of dumping the user's table.

Command:  
```
sqlmap -u "http://127.0.0.1:8090/Less-1?id=1" --level=2 --risk=2 -D security -T users --dump
```
Output:  
<img width="875" height="1138" alt="image" src="https://github.com/user-attachments/assets/7be097dc-456c-4937-9186-542d072749c9" />
