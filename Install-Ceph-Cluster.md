**Pre-requisites:** The host OS must have the vagrant v2.2.0, virtualbox v5.2.22 and ansible v2.7.2 pre-installed. Certain steps (1 and 7) provide instructions for configuring proxy server access settings. In case the host OS has direct access to Internet, these proxy configuration steps should be skipped.

1. In case the host OS accesses Internet via a proxy server at acl-pod2.acl.st.lab.au.dk, set the following environment variables.
   ```shell
   export http_proxy="http://acl-pod2.acl.st.lab.au.dk:8888"
   export https_proxy="http://acl-pod2.acl.st.lab.au.dk:8888"
   ```
   These variables should be added to `.profile` to make the settings effective across multiple login sessions.

2. Install the necessary vagrant plugins
   ```shell
   vagrant plugin install vagrant-proxyconf
   vagrant plugin install vagrant-vbguest
   ```

3. Clone Ceph code base
   ```shell
   git clone https://github.com/AgileCloudLab/ceph-ansible.git
   ```

4. Create the host VMs of the Ceph Cluster
   ```shell
   cd ceph-ansible
   vagrant up --no-provision --provider=virtualbox
   vagrant status   #check to make sure all five VMs (one mon, 3 osds and one client) are running.
   ```

5. Configure the Ceph cluster on the running host VMs
   ```shell
   vagrant provision
   ```

6. Prepare the client VM
   ```shell
   vagrant ssh client0
   sudo apt-get install g++
   sudo apt-get install librados-dev
   ```

7. Add proxy variables to shell profile inside the client VM. Repeat step-1 inside client0 VM.

8. Perform all the programming inside the client VM.
