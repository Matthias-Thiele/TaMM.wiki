Passwords are not assigned by the administrator and cannot be viewed by him. They are only stored in the database as a hash with salt. If the application server works with HTTPS, they cannot be accessed by third parties.

To prevent brute force password attacks, some systems simply block a user after a small number of failed attempts. However, this leads to an increased burden on administration (to reactivate accounts) and effectively to a denial of service situation if the attacker knows one or more user names. He can then simply intentionally carry out failed logins and thus immediately block an account again. For this reason, such a simple system was omitted.

The next stage would be when the system reacts with a waiting time for the response after a number of failed attempts. On the one hand, this puts unnecessary strain on the server with open connections during the waiting time and, on the other hand, this still leaves a limited denial of service for the legitimate user, who may also be subject to waiting times.

TaMM uses a modified system. The blocking time is not based on the user name, but rather on the IP address from which the login attempt comes. This means that an attacker will also be blocked if he tries out a large number of different users. A regular user coming from a different IP address will not experience any additional waiting time.

The IP addresses of failed login attempts are stored in the system. This is also permissible according to data protection law, as this storage serves to prevent illegal access.