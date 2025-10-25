# VPS Quick Setup

Automate VPS setup by adding basic security config and supplying some necessary dependencies

## How it works ? (WIP)

This tool aims to make the provisionning of a VPS a breeze using Ansible playbooks, the following sections describe the provisionning steps:

### Base

Setup the following basic VPS configuration:

- Ensure required packages are installed
- Install `aptitude` package manager (`apt` replacement and Ansible friendly)
- Make `sudo` passwordless
- Create a specified user with `sudo` privileges
- Automatically add local public key for the user
- Restrict root SSH login to key auth only
- Disable password authentication
- Allow only `OpenSSH` through UFW

### Common

- Install OpenJDK and OpenJRE + set `JAVA_HOME` environment variable

### Others

- Install docker [geerlingguy.docker](https://github.com/geerlingguy/ansible-role-docker) role

## References

- [Ansible documentation](https://docs.ansible.com/)
- [Creating an Ansible playbook to provision my Ubuntu VPS](https://www.jitsejan.com/creating-ansible-deployment-for-ubuntu-vps)
