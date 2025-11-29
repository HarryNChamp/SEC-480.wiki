First, we need to ssh into shadowfax like so:

<img width="525" height="477" alt="image" src="https://github.com/user-attachments/assets/bead537a-7397-4629-b001-64161bdd5840" />

We can run a netcat here to see what ports this is connected to:

<img width="573" height="149" alt="image" src="https://github.com/user-attachments/assets/5c0b5ce8-395b-4209-834b-ffdb182deab1" />

Next, we'll set up a proxy to elrond with port forwarding:
<img width="525" height="538" alt="image" src="https://github.com/user-attachments/assets/e9691245-1fad-407d-9768-c66c97382f54" />

<img width="488" height="74" alt="image" src="https://github.com/user-attachments/assets/da2863c5-c4ee-4d81-9792-a2d20a2ac342" />

With this info we see that active directory is being used and that we have to find an admin user. we know that the admin user is most likely using -adm sooooooo:

<img width="572" height="466" alt="image" src="https://github.com/user-attachments/assets/c8071976-eca5-4b9a-99ef-917c57bf9e41" />

bingo! root flag attained
