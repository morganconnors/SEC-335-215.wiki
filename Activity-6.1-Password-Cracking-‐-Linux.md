# Deliverables

## Deliverable 1

> Deliverable 1. Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.

`peregrin.took` has more privileges - I used this user.  
<img width="765" height="353" alt="image" src="https://github.com/user-attachments/assets/eb403d50-b55b-480b-b9c9-e7a1e9e78a08" />
<img width="1182" height="243" alt="image" src="https://github.com/user-attachments/assets/4a854fd1-4bf9-4039-bfc5-d5c0b7cb2511" />


## Deliverable 2
> Deliverable 2. Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this.

In /etc/shadow, the `$6` value at the start of the hash indicates which hashing algorithm is used. In this case, it is SHA-512 (source: https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

<img width="1522" height="237" alt="image" src="https://github.com/user-attachments/assets/d53a826e-6c3b-49e1-a5ea-6470bb184cb8" />

## Deliverable 3

> Deliverable 3. Examine user Galadriel's shadow entry.  
>    What is the salt?  
>    What is the hashed salt+password?  
>  
> Provide a screenshot that shows each explicitly labeled.  Note, you may see a different format between password hashes.  
> Some explicitly indicate the number of "rounds".  

<img width="741" height="222" alt="Untitled" src="https://github.com/user-attachments/assets/8325e744-1f91-4fcd-8545-cebfbacb1402" />

## Deliverable 4
> Deliverable 4. Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR. Provide a screenshot showing your results. 

<img width="452" height="166" alt="image" src="https://github.com/user-attachments/assets/67768cff-083f-464c-bc63-fa478e733c25" />

<img width="1036" height="180" alt="image" src="https://github.com/user-attachments/assets/961630b6-8732-4130-8667-ed21e1ad903a" />

<img width="671" height="184" alt="image" src="https://github.com/user-attachments/assets/e70f8e56-b327-4cf6-b3ca-f81186046978" />

## Deliverable 5
> Deliverable 5. Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry

<img width="1507" height="269" alt="image" src="https://github.com/user-attachments/assets/f25822cf-8fd7-44bf-ae3f-b29e23815699" />

## Deliverable 6
> Deliverable 6. Crack at least one of the hashes using hashcat and show the result in a screenshot similar to the one below:

<img width="892" height="348" alt="image" src="https://github.com/user-attachments/assets/eae25f97-1490-43e6-a98f-1d07e6afb9ea" />

## Deliverable 7
> Deliverable 7. Start a text or csv or markdown file similar to the one below. Include your successful guesses from Week 5 as well as the cracks from this week. We will need this data in our future adventures. A listing or screenshot of all your acquired passwords. This type of material is normally called "loot" in hacker parlance. Documenting uncracked hashes is also a great idea. You may have better luck cracking them as you learn more about your target or decide to crack on a real workstation instead of a kali vm.

[Link](https://github.com/morganconnors/SEC-335-215/tree/main/loot)

## Deliverable 8
> Deliverable 8. Develop your own password cracking content page within your tech-journal or extend the password guessing content already created. You can include both tools in this page or create a page per tool. Provide associated links.
Document the following:
> 
>     How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.
>     The format of the shadow file, with emphasis on username, algorithm, salt and hash.  
>     The use of unshadow
>     Cracking with john
>     Cracking with hashcat
>     Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program. Find a good reference that relates the code in the shadow file ($6$ or other) to the algorithm. Link to that.

[Link](https://github.com/morganconnors/SEC-335-215/wiki/Password-Cracking)

## Deliverable 9
> Deliverable 9. As always, reflect on this lab and any challenges or areas you are not clear on. What do you think about password generators and managers now?

This was fine, if not a bit tedious or boring because of waiting. I still think password managers are good.