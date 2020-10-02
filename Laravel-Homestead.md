# Download và cài đặt 
1. Vagrant 
https://www.vagrantup.com/downloads
2. Virtualbox
https://www.virtualbox.org/wiki/Downloads
3. Source [Laravel Homestead](https://bisync-my.sharepoint.com/:u:/g/personal/tailm_bisync_co_jp/EZXdLACgRxBKmfa3fbXDjJMBaTBZYSkve0oplrwq8Knvbw?e=cFcJc8)

# Cài đặt Laravel Homestead
1. Giải nén file **laravel-homestead.zip**
2. Copy folder **.vagrant.d** và **.ssh** vào folder C:\Users\ {username}\
4. Copy source code vào folder **source** (~\mutil_project\source)
5. Chỉnh sửa file config **Homestead.yaml** trong folder **homestead** (~\mutil_project\homestead\Homestead.yaml)

Cài đặt IP và cấu hình của máy ảo :
```
ip: "192.168.10.10"
memory: 4048
cpus: 3
provider: virtualbox
```
Nếu bị lỗi trùng tên homestead thì có thể thêm tên mới vào file config 
```
name: {newname}
```
Cài đặt đường dẫn cho các project theo cấu trúc như sau
```
folders:
    - map: ~/source/{projectname}/
      to: /home/vagrant/source/{projectname}/
sites:
    - map: {tên miền của project}
      to: /home/vagrant/source/{projectname}/web/public
```
Ví dụ:
```
folders:
  - map: ~/source/riskman/
    to: /home/vagrant/source/riskman/
  - map: ~/source/laravel_core/
    to: /home/vagrant/source/laravel_core/
  - map: ~/source/ftm/
    to: /home/vagrant/source/ftm/
sites:
  - map: local-risk.betech.com
    to: /home/vagrant/source/riskman/web/public
  - map: local-blab.betech-vn.com
    to: /home/vagrant/source/laravel_core/web/public
  - map: local-ftm.betech-vn.com
    to: /home/vagrant/source/ftm/web/web
    type: yii
    hhvm: true
```
Lưu ý: đối với dự án dùng Yii thì thêm 
```
    type: yii
    hhvm: true
```
6. Cấu hình file host (C:\Windows\System32\drivers\etc\host):
Ví dụ:
```
192.168.10.10   local-risk.betech.com
192.168.10.10   local-blab.betech-vn.com
192.168.10.10   local-ftm.betech-vn.com
```
7. Mở terminal bằng cách ấn shift+chuột phải tại folder homestead sau đó run lệnh **vagrant up**
8. Sau khi chạy xong có thể vagrant ssh và cd vào thư mục project cần làm bình thường.
![image](https://user-images.githubusercontent.com/65880494/94889827-b94fdb00-04a7-11eb-9c21-9b333b458152.png)

# Lưu ý: 
Nếu có thay đổi file Homestead.yaml thì file chạy lệnh sau để cập nhật:
```
vagrant reload --provision
```
Tài khoản truy cập mysql
```
username: homestead
password: secret
```

