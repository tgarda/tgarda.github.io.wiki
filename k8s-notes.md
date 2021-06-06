These are unrelated k8s notes.

- general health-check: 
kubectl cluster-info
***
The connection to the server 192.168.1.26:6443 was refused - did you specify the right host or port?
- error on a master node

The connection to the server localhost:8080 was refused - did you specify the right host or port?
- error on a workernode

- after restarting Ubuntu
- fix:<br/>
sudo -i   
swapoff -a   
exit  
- OPTIONAL: to check that it works: strace -eopenat kubectl version
***

