# DRAFT TEMPLATE; NOT VERIFIED IN PRODUCTION!
## input needed! ;)
To re-use the e-mail servers and protection that has been established for your main domain you need to create the following entries in DNS:
1. MX records that point to your main domains e-mail servers
2. TXT record for SPF policy "v=spf1 include:coompany[dot]com -all"
3. CNAME record(s) pointing to the main domain DKIM selector(s)
4. CNAME record pointing to main domain DMARC record (_dmarc.coompany[dot]com)

