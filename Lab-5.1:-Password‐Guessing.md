# Deliverables

## Deliverable 1
> Deliverable 1. Provide a screenshot that shows the lookup and reported hostname.

`nslookup 10.0.5.21 10.0.5.22`
<img width="475" height="72" alt="image" src="https://github.com/user-attachments/assets/552fe37b-8d55-4f1c-bd46-f1173e9ea8ee" />

## Deliverable 2
> Deliverable 2. Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.

```
sudo nmap -sV -p- 10.0.5.21
```

## Deliverable 3
> Deliverable 3. Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.

```
dirb http://10.0.5.21 -r
```

<img width="548" height="629" alt="image" src="https://github.com/user-attachments/assets/053d2faf-6dab-4633-a0d3-d2cf0e90a8ea" />

## Deliverable 4
> Deliverable 4. Provide a screenshot that displays a prompt when attempting to access a protected directory.

<img width="715" height="344" alt="image" src="https://github.com/user-attachments/assets/b19aff91-1cf0-4dcb-a160-77ead0feb83b" />

## Deliverable 5
> Deliverable 5. For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)



## Deliverable 6

## Deliverable 7

## Deliverable 8
