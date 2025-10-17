# Useful tools

On Kali - `dig` and `nslookup`. 

# Basic queries

```
# A record lookup
dig example.com A

# Mail servers
dig example.com MX

# Nameservers
dig example.com NS

# All records
dig example.com ANY

# Using nslookup
nslookup -type=mx example.com
```
# Zone transfer

```
# Attempt zone transfer
dig axfr @ns1.example.com example.com
```
