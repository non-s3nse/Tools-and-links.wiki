
Enumerates the encryption protocols on port 443: 
 
nmap -sV -p 443 --script ssl-enum-ciphers <Host> 

Displays the certificate on a remote server: 

nmap --script=ssl-cert.nse -p 443 <Host>  