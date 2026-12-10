# Day-2-training

## Ansible Install Nginx on Codefly Server

- name: Install Nginx on codefly Server
  hosts: all
  become: yes
  tasks:
  - name: Install Nginx
    yum:
    name: Nginx
    state: present

## Docker --version

## docker run ubuntu echoo "hello india"

FROM ubuntu:20.04
CMD ["echo","Hello India"]
