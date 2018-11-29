The Ceph cluster is deployed under *scaledemo* user namespace on *acl-pod2.acl.st.lab.au.dk* server. The deployed Ceph cluster contains one monitor, one manager and three object storage devices.

1. Login to the server as `scaledemo` user.    
   ```shell
   chmod 600 <scaledemo-private-key>
   scp <scaledemo-private-key> auXXXXXX@ssh.au.dk:.
   ssh auXXXXXX@ssh.au.dk
   ssh -i <scaledemo-private-key> scaledemo@acl-pod2.acl.st.lab.au.dk
   ```

1. Check the status of the cluster components.
   ```shell
   cd ceph-ansible
   vagrant status
   ```
   You should see the following output.
   ```
   Current machine states:
   
   mgr0                      running (virtualbox)
   client0                   running (virtualbox)
   mon0                      running (virtualbox)
   osd0                      running (virtualbox)
   osd1                      running (virtualbox)
   osd2                      running (virtualbox)

   This environment represents multiple VMs. The VMs are all listed
   above with their current state. For more information about a specific
   VM, run `vagrant status NAME`.
   ```

1. Login to Ceph client
   ```shell
   vagrant ssh client0
   ```

1. Verify the Ceph client configuration.    
    The client's access to Ceph cluster is dictated by `/etc/ceph/ceph.conf` configuration file. Do not modify this file. Any manual changes to this file get overwritten by Ansible during the next reconfiguration of the Ceph cluster.
   ```shell
   cat /etc/ceph/ceph.conf
   ```

1. Check the health of the Ceph cluster.
   ```shell
   ceph status
   ```
   You should see the an output similar to the following output.
   ```shell
     cluster:
       id:     ae160978-11b4-4dfe-b168-864d5a769b0f
       health: HEALTH_WARN
               application not enabled on 1 pool(s)
 
     services:
       mon: 1 daemons, quorum mon0
       mgr: mgr0(active)
       osd: 6 osds: 6 up, 6 in
    
     data:
       pools:   1 pools, 128 pgs
       objects: 4 objects, 79B
       usage:   646MiB used, 63.2GiB / 63.8GiB avail
       pgs:     128 active+clean
   ```
