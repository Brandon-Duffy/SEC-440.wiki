On Vyos machines, change default password:


configure
set system login user [username] authentication plaintext-password [password]
commit
save

Change Vyos IP address:

configure
set interfaces ethernet <interface> address <address>
set interfaces ethernet eth0 description WAN
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
