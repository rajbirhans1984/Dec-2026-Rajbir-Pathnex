# Day-23-training

## Ansible Install Nginx on codefly server

- name: Install Nginx on codefly server
  hosts: all
  become: yes
  tasks:
- name: Install Nginx
  yum:
  name: Nginx
  state: present

- name: Start Nginx
  services:
  name: Nginx
  state: started
  enabled: yes

  ## Docker --version
  - docker run ubuntu echo "Hello codefly"

  FROM ubuntu:20.04
  CMD ["echo", "Hello codefly"]
