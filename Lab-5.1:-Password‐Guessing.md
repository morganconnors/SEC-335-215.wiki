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

<img width="1186" height="534" alt="image" src="https://github.com/user-attachments/assets/7fbcf5d0-aacd-41aa-8a09-2ca550943b8f" />

## Deliverable 5
> Deliverable 5. For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)

CEWL:  
<img width="632" height="173" alt="image" src="https://github.com/user-attachments/assets/80f1705a-7f1c-4ffb-8be3-72e81bff6aa8" />

Into RSMANGLER:

<img width="1032" height="167" alt="image" src="https://github.com/user-attachments/assets/b33795a3-8cd3-484b-9f74-22f9ec686f59" />

hydra:  
<img width="1466" height="205" alt="image" src="https://github.com/user-attachments/assets/18d02c44-04ba-46f3-9e86-edec44310b67" />

passwords:  
pippin = adminPippin  
frodo = 1Brandywine  
bilbo = Rivendell107  
samwise = RosieRosie  

## Deliverable 6
> Deliverable 6. Submit screenshots of your tool of choice reporting successful ssh password guesses of at least 3 member's linux accounts.

ssh attempts:  
<img width="1172" height="252" alt="image" src="https://github.com/user-attachments/assets/0becf0d3-f1c4-49e0-8e79-1d3f485ea0c6" />

passwords:  
peregrin.took = 28Peregrin  
frodo.baggins = Strider2020  
bilbo.baggins = Frodo2013  
samwise.gamgee = Mallorn79   

## Deliverable 7
> Deliverable 7. Journal. Create a content page on password guessing and cracking. Provide a link to the page. Make sure to include
> 
>     Notes on using CEWL
>     Notes on using rsmanglier with parameters
>     Make note of any issues and how they were resolved
>     Notes on medusa, hydra, ncrack - whatever you used



## Deliverable 8
> Deliverable 8. Reflection. This is a good time to reflect on your own passwords. Answer the following and provide a link (if your wiki is public, just answer in the submission rather than posting your weaknesses to the internet).  
> 
>     Are your own passwords guessable?
>     Are they repeated over multiple systems and services?
>     Are they included in lists such as rockyou?  
>     How can you improve your password tradecraft?
>     What are you doing right?

No, my passwords aren't really guessable - they're all random and made by a password generator. They're mostly all different for different sites and services. They are definitely not in rockyou.txt and I don't think my "password tradecraft" needs to improved all that much.

Currently, I have a main password manager account that I store most passwords in and anything that I need regularly I have memorized. I have 2fa w/ a hardware key on any website I think is important.