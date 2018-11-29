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

1. Check the Cluster object storage statistics
   ```shell
   rados df
   ```
   You should see the an output similar to the following output.
   ```shell
   POOL_NAME USED OBJECTS CLONES COPIES MISSING_ON_PRIMARY UNFOUND DEGRADED RD_OPS RD    WR_OPS WR   
   data       79B       4      0     12                  0       0        0     19 19KiB      9 5KiB 

   total_objects    4
   total_used       646MiB
   total_avail      63.2GiB
   total_space      63.8GiB
   ```

1. See all the objects present in the *data* pool.
   ```shell
   rados -p data ls
   ```
   You should see the an output similar to the following output.
   ```shell
   date
   hello
   client
   hw
   ```
   Each of the lines correspond to one key which points to one object that is already stored in the cluster.

1. To retrieve an already stored object, you can use the `get` command.
   ```shell
   rados -p data get <key> <out-file>
   ```
   The object pointed to by `key` is downloaded and stored in `out-file`.

1. To store an object, you can use the `put` command.
   ```shell
   rados -p data put <key> <in-file>
   ```
   The contents of `in-file` are stored as object and are referenced by `key`.

1. Writing C++ programs to access the Ceph cluster. Please see [librados tutorial](http://docs.ceph.com/docs/master/rados/api/librados-intro/) for writing C++ programs to access the cluster. The available Ceph configuration in `/etc/ceph/ceph.conf` is sufficient to access the deployed Ceph cluster from with in the C++ programs.


