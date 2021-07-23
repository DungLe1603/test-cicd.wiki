# I. CI/CD 
## 1. Requirments
* Github account (Gitlab)
* CircleCI account (Login by gitHub)
* Your repository (project) is added to CircleCI
* SSH key of your device and VPS

## 2. Config CircleCI
* The presence of a .circleci/config.yml file in your CircleCI-authorized repository branch indicates
  that you want to use the 2.x infrastructure.
```
<project_name>
|----.circleci
|    |----config.yml
```
* This is an example configuration
```
version: 2
jobs:
  build:
    docker:
      - image: circleci/php:7.2-apache-stretch-node-browsers

    steps:
      - checkout
      - run: sudo apt update
      - run: sudo docker-php-ext-install zip

      # Composer
      - restore_cache:
          name: Restore composer cache
          keys:
            - composer-{{ checksum "composer.json" }}
            - composer-
      - run: composer install -n --prefer-dist
      - save_cache:
          name: Store composer cache
          key: composer-{{ checksum "composer.json" }}
          paths:
            - vendor

      # Test for CI
      - run: ./vendor/bin/phpcs -n --standard=phpcs.xml

  deploy:
    machine:
      enabled: true
    steps:
      - add_ssh_keys:
          fingerprints:
            - ...
      - run:
          name: Deploy Over SSH
          command: ssh <key_name>@<domain> <commands>

workflows:
  version: 2
  build-and-deploy:
    jobs:
      - build
      - deploy:
          requires:
            - build
          filters:
            branches:
              ...
```

## 3. Config Server
* Send public key to VPS to request permission from server
```
ssh-rsa
<local_ssh_key>
```
* Add private key to CircleCI to accept deployment permission from Github of CircleCI
  - Go to app on CircleCI, open project
  -> Setting
  -> SSH Permission
  -> Add SSH key
```
-----BEGIN RSA PRIVATE KEY-----
<SSH_Private_key>
-----END RSA PRIVATE KEY-----
```
* Add public key of VPS to configure Github account to use SSH remote
  - Open the repository
  -> Setting
  -> Deploy key
  -> Add Deploy key: Fill out your public key and click `Add key`
```
ssh-rsa
<vps_ssh_key>
```
* Add key fingerprint to config.yml to deploy over SSH key
```
- add_ssh_keys:
    fingerprints:
      - "--:--:--:--:--:--:--:--:--:--:--"
```

## 4. Note
* Use SSH key without password for deployment
* Use SSH remote of repository to avoid request username/password

# II. Related documents
## 1. PSR-2: Coding Style Guide
* This guide extends and expands on PSR-1, the basic coding standard.
* The intent of this guide is to reduce cognitive friction when scanning code from different authors. It does so by 
 enumerating a shared set of rules and expectations about how to format PHP code.    
* For the detail, please take a look at:
  [PSR-2](https://www.php-fig.org/psr/psr-2/)

## 2. CircleCI
* This document is a reference for the CircleCI 2.x configuration keys that are used in the config.yml file.
* Table of Contents
```
version
orbs (requires version: 2.1)
commands (requires version: 2.1)
parameters (requires version: 2.1)
executors (requires version: 2.1)
jobs
    <job_name>
    environment
    parallelism
    docker / machine / macos / windows (executor)
    branches
    resource_class
    project_slug
    steps
        run / checkout / step_remote_docker / cache / deploy / store / attach / add_ssh_key 
        ...
workflows
    version
    <workflow_name>
      triggers
          schedule
          ...
    jobs
        <job_name>
        ...
```
* For the detail, please take a look at: 
[CircleCI 2.0](https://circleci.com/docs/2.0/)

## 3. SSH key (Secure Shell)
* SSH keys are authentication credentials
* Ssh key structure
  - Public key
  - Private key
  - Key fingerprint
  - Key name (comment)
  - Key password (optional)
* For the detail, please take a look at: 
  [SSH key](https://www.ssh.com/ssh/key)
* For creating and adding to Github, please follow: 
  [Generating SSH key and adding to Github](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)