# cewl

Basic Usage:
```
cewl https://example.org -w wordlist.txt
```
Useful Params:

    -d <depth> - Spider depth (default 2)
    -m <length> - Minimum word length (default 3)
    -w <file> - Write output to file
    --lowercase - Convert words to lowercase
    -e - Include email addresses

Example:
```
cewl -d 3 -m 6 -w wordlist.txt https://example.org
```

# rsmangler

Basic Usage:
```
rsmangler --file input --output mangled
```
Useful Params:

    --file <input> - Input wordlist
    --output <output> - Output file
    --min <length> - Minimum word length
    --max <length> - Maximum word length
    --perms - Generate permutations
    --pna - Prepend/append numbers and symbols

Example:
```
cewl https://example.org -w words
rsmangler --file words --output mangled
```

# Hydra

Example: 

```
hydra -l username -P passwords.txt 10.0.5.21 http-get /admin
```

# Shadow file

Good resource [here](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

# Unshadow

```
unshadow passwd shadow > unshadow
```

# John

```
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

Useful Params: 

    --format=sha512 - good for using specific hash type

# Hashcat

```
hashcat -m <mode> -a <attack> -o output.txt hashfile wordlist
```