# Day-16-training

## Ansible Install Nginx on Codefly Server

- name: Install Nginx on codefly server
  hosts: all
  become: yes
  tasks:
- name: install Nginx
  yum:
  name: Nginx
  state: present

## Docker --version

### docker run ubuntu echo "Hello codefly"

FROM ubuntu:20.04
CMD ["echo", "Hello codefly"]
