# Deliverables

## Deliverable 1
> Deliverable 1. Using the code above, create a file called effective_user.c and compile and execute the file as a normal user and using sudo. Provide a screenshot similar to the one below.

<img width="526" height="569" alt="image" src="https://github.com/user-attachments/assets/bba9be5f-05eb-4c45-bc08-556e8915bc73" />

## Deliverable 2
> Deliverable 2. What are the octal (numeric) permissions of the effective_user program? Using ls -l you should be able to calculate these permissions, you can also use the "stat" program as a shortcut. Remember r=4,w=2, x=1, and "-" is a 0

The numeric permissions are `775` - the `0` just indicates that special permissions (setuid, setguid, etc) are not set.

<img width="911" height="370" alt="image" src="https://github.com/user-attachments/assets/196b39e0-cc87-49cd-89ff-09b27a469677" />

## Deliverable 3
> Deliverable 3. Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user. Provide a screenshot similar to the one below:

Changed user to `root` (I don't know why it did funny colors but w/e)

<img width="512" height="90" alt="image" src="https://github.com/user-attachments/assets/d7f46510-2dbd-413d-aa6d-9de9018771b7" />

Changed `suid` bit.

<img width="503" height="89" alt="image" src="https://github.com/user-attachments/assets/0f3dcae8-c682-4814-ba69-ad592191f5d3" />

## Deliverable 4
> Deliverable 4. Hit the internet and find a means to search for suid programs across your kali system. Do so as a normal user as this is a privilege escalation technique you might use. Make sure to document this. You will need to deal with permissions errors by piping those to /dev/null. Provide a screenshot showing your command and listing similar to that below. Your own sudo program should be in the list.

Ok, I can just run `find /<dir> -perm /u=s,g=s 2>/dev/null` (getting rid of errors bc there will be many). Sample below: 

<img width="632" height="273" alt="image" src="https://github.com/user-attachments/assets/b51d1d23-8977-465a-b052-e472101b3b8c" />

## Deliverable 5
> Deliverable 5. A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.

`find / -perm -4000 2>/dev/null`

The file in question is `/usr/bin/booger`.

## Deliverable 6
> 
Deliverable 6. Consider the following screenshot. This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command.

<img width="613" height="264" alt="image" src="https://github.com/user-attachments/assets/f0360e47-35b0-4fcb-91f9-637dd7fad1bb" />

## Deliverable 7
> Deliverable 7. A world writable file has been hidden on rocky. Please hunt it down. Provide a screenshot that shows the command and file found. It will start with an 's'. (note, the sys and proc directories will give you a lot of false positives)

```
find /<dir> -perm /o=w 2>/dev/null
```

File is `/usr/share/games/solitaire`.

## Deliverable 8
> Deliverable 8. Document your suid and world writable hunting techniques in your tech journal. You may have a need for them later. Provide a link to this technical article. No reflection is required.

This is my techjournal.