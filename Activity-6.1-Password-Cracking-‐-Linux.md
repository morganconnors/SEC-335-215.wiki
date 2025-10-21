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

## Deliverable 5
> Deliverable 5. Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry

