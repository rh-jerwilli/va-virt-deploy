vm-deploy-virt
=========

basic deployment of rhel machine.

Requirements
------------

redhat.openshift.virtualization collection/EE

Role Variables
--------------

# defaults file for vm-deploy-virt
# General VM identity
vm_name: demo-rhel9
vm_namespace: default
vm_app_label: demo-vm

# VM sizing
vm_cpu_request: "2"
vm_memory_request: "4Gi"
vm_storage_request: "30Gi"

# OS image / preference
# Name of DataSource for templates, by default this is openshift-virtualization-images
vm_preference_os: rhel9
vm_custom_template_namespace: openshift-virtualization-os-images
vm_instance_type: u1.medium

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

Jeremy Williams - Senior Consultant@redhat