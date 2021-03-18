# What is this?

This is a Vagrant and Ansible project used to manage (create, update, restart, etc) boxes in VirtualBox and DigitalOcean and provision them with the dependencies needed to run [parse-server](https://github.com/ParsePlatform/parse-server/) and the [parse-dashboard](https://github.com/ParsePlatform/parse-dashboard).

# Requirements

`ansible-galaxy collection install community.digitalocean`

# Environments

All environments are fedora-25.

## Production

* DNS by DuckDNS
* Letsencrypt certificate for MongoDB and Nginx (the same certificate for both)

## Test

* DNS by DuckDNS
* Letsencrypt certificate for MongoDB and Nginx (the same certificate for both)

## Development

* VirtualBox VM
* Self-signed certificate

# Requirements

* [Vagrant](https://www.vagrantup.com/)
* [vagrant-digitalocean](https://github.com/devopsgroup-io/vagrant-digitalocean)
* [vagrant-hostmanager](https://github.com/devopsgroup-io/vagrant-hostmanager)

        $ vagrant plugin install vagrant-hostmanager

* [Ansible](https://www.ansible.com/)
* VirtualBox

# Setup

* Clone this repo

* Init the Vagrant environment

    ```
    $ vagrant init
    ```

* Copy *Vagrantfile.example* to *Vagrantfile*

* Copy *./provisioning/group_vars/all.example.yml* and edit:
    * The path to the SSH public key corresponding to the SSH key to be used to log into the box.

            ssh_pub_key_root: "{{ lookup('file', '<...>') }}"
            ssh_pub_key_vagrant: "{{ lookup('file', '<...>') }}"

## Production/test

These are the same, except test is being set with less RAM/CPU.

* Edit *./provisioning/group_vars/all.yml*:
    * The nouser URL used to update the host in the DuckDNS service:

            dns_update_url: <...>

    * The email used to generate and sign the SSL certificate in Letsencrypt:

            cert_email: <...>

* Copy the following files removing the *.example* and editing the lines:

    * *./Vagrantfile.example*

            override.ssh.private_key_path = '<...>'
            provider.token = '<...>'
            :duckdns_host => "<...>"

    * *./provisioning/inventories/<test|production>/hosts.example*

            ourname.duckdns.com

    * *./provisioning/inventories/<production|test>/group_vars/main/vars.example.yml*

            :::yaml
            mongodb_root_password: "<...>"
            
            mongodb_parse_password: "<...>"
            
            parse_dashboard_password: "<...>"
            
            aws_access_key_id: "<...>"
            aws_secret_access_key: "<...>"
            aws_bucket: "<...>"         

* Create the box in DigitalOcean

    ```
    $ vagrant up test --provider digital_ocean
    ```

The DigitalOcean droplet will be created and provisioned.

## Development

* Edit */provisioning/inventories/development/group_vars/main/vars.example.yml* using preferably default passwords: mongodb/parse/dashboard. Set AWS secrets if you want to restore a MongoDB backup from S3.

* Create the VM

        $ vagrant up development --provider virtualbox

The VM will be created, but not provisioned because the IP of the box must be set in Ansible inventory.

* Get the IP of the created VM logging in and checking the eth1 interface

        [local]$ vagrant ssh development
        [development]$ ifconfig

* In *./provisioning/inventories/development/hosts.example*, replace `<...>` with the IP from the previous step.

* Provision the VM

        $ vagrant provision development

# Addendum: List of file that have to be created
```
provisioning/inventories/perftest/group_vars/main/vars.yml
provisioning/inventories/development/group_vars/main/vars.yml
provisioning/inventories/test/group_vars/main/vars.yml
provisioning/group_vars/all.yml

Vagrantfile
provisioning/inventories/perftest/hosts
provisioning/inventories/development/hosts
provisioning/inventories/test/hosts
```
Do not add these files to version control. Keep the examples instead.