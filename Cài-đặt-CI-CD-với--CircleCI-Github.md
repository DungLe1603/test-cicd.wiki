## I. Chuẩn bị
Trước khi cài đặt CI/CD, bạn cần có:
* Tài khoản Github
* Tài khoản CircleCI(Login bằng GitHub)
* Mã nguồn của dự án cần cài đặt, dự án này đã được thêm vào CircleCI
* SSH key từ thiết bị của bạn và của máy chủ VPS

## II. Cấu hình
### 1. Cấu hình cho CircleCI trong mã nguồn
* Tạo file .circleci/config.yml trong mã nguồn
```
<project_name>
|----.circleci
|    |----config.yml
```
* Dưới đây là một file cấu hình mẫu (sử dụng cho CircleCI 2.*, mã nguồn PHP, môi trường Docker)

  Trong đó:
   - `build`(tương ứng với CI): Cài đặt môi trường và công cụ, kiểm tra mã nguồn (conventions), build dự án
   - `deploy` (tương ứng CD): Chuẩn bị mã nguồn, xác nhân truy cập vào máy chủ, triển khai mã nguồn trên máy chủ vps
   - `jobs` khai báo các công việc cần thực hiên
   - `workflows` khai báo điều kiện và thứ tự thực hiện các công việc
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

### 2. Cấp quyền truy cập từ máy chủ VPS
  * Tạo ssh key trên máy cá nhân
    - Đối với Window: sử dụng [PuTTYgen](https://www.puttygen.com/)
    - Đối với Linux/Mac: Sử dụng [Terminal](Terminal)
  * Thêm `public key` vào máy chủ vps
    (Có thể yêu cầu Admin thực hiện thêm công việc này)

Public key có định dạng:
```
ssh-rsa
<local_ssh_key>
```

### 3. Cấp quyền truy cập từ CircleCI
  * Thêm `Private key` (đã tạo từ mục 2) vào CircleCI:

    Truy cập vào dự án cần cấu hình trên CircleCI
     -> Vào `Setting`
     -> Chọn `SSH Permission`
     -> Chọn `Add SSH key`
     -> Thêm _Private key_ vào và lưu lại

Private key có định dạng: 
```
-----BEGIN RSA PRIVATE KEY-----
<SSH_Private_key>
-----END RSA PRIVATE KEY-----
```

### 4. Xác nhận key trong file cấu hình config.yml
  * Thêm `Key Fingerprint` của key (đã tạo từ mục 2) vào file config.yml (đã tạo từ mục 1)

```
  ...
      - add_ssh_keys:
          fingerprints:
            - "--:--:--:--:--:--:--:--:--:--:--"
```

### 5. Cấp quyền truy cập từ Github (nếu cần clone từ repo github về vps)
  * Tạo ssh key trên máy chủ vps

    Cách tạo tương tự trên máy cá nhân
  * Thêm `Private key` vào Github:

    Truy cập vào dự án cần cấu hình trên Github
     -> Vào `Setting`
     -> Chọn `Deploy key`
     -> Thêm _Public key_ vào và lưu lại

Public key có định dạng:
```
ssh-rsa
<vps_ssh_key>
```

### 6. Chú ý
* Sử dụng SSH key không mật khẩu để cấu hình
* Sử dụng SSH remote của Github Để tránh yêu cầu tên đăng nhập và mật khẩu.