The first thing that I did was run a netcat against the ip we were given to see what ports were open
<img width="526" height="69" alt="image" src="https://github.com/user-attachments/assets/d74c5a0b-5fa7-4f0f-9963-1df12f05d252" />

This allowed me to see what ports could potentially be exploited. 7070 seemed peculiar, so I ran and nmap on that with a regular cmd terminal
<img width="796" height="264" alt="image" src="https://github.com/user-attachments/assets/684bd83e-5414-4536-8f26-c7d5c3345649" />

This lead me to find something called "realserver"  so I did some digging on that and found this [exploitdb](https://www.exploit-db.com/exploits/49613) page.

Using metasploit and the exploit script, I made my own exploitation script that I think will work here: 

<img width="899" height="1120" alt="image" src="https://github.com/user-attachments/assets/95a58dd5-a8b9-44eb-88bd-a3456547741e" />


