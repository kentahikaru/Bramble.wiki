Make ssh work with ansible: <br>
```
ssh-keygen -t rsa -b 4096 -C "<email>"  
ssh-agent bash  
ssh-add ~/.ssh/id_rsa  
```

src: https://docs.ansible.com/ansible/latest/user_guide/connection_details.html#connections
