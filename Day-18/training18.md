# Day-18-training

## Ansible Install Nginx on Codefly Server

- name: Install Nginx on Codefly Server
  hosts: all
  become: yes

  tasks:
  - name: Install Nginx
    yum:
    name: Nginx
    state: present

## Docker --version

## docker run ubuntu echo "Hello Codefly"

FROM ubuntu:20.04
CMD ["echo","Hello Codefly"]
