# Deliverables

## Deliverable 1

> Deliverable 1. Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.

## Deliverable 2
> Deliverable 2. Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this.

## Deliverable 3

> Deliverable 3. Examine user Galadriel's shadow entry.  
>    What is the salt?  
>    What is the hashed salt+password?  
>  
> Provide a screenshot that shows each explicitly labeled.  Note, you may see a different format between password hashes.  
> Some explicitly indicate the number of "rounds".  

## Deliverable 4
> Deliverable 4. Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR. Provide a screenshot showing your results. 

## Deliverable 5
> Deliverable 5. Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry