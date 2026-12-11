## run 1 server ubuntu bằng docker

```bash
docker run -d -it --name ubuntu-demo ubuntu:26.04

# truy cập vào máy ubuntu
docker exec -it ubuntu-demo bash
```

## ls
```bash
ls
# list ra danh sách

ls -l
# list ra danh sách theo dạng cột

ls -a
# hiển thị file ẩn

ls -la
# vừa hiển thị file ẩn, vừa hiển thị cột
```

## cd - change directory (path)
```bash
cd
# di chuyển tới thư mục cá nhân (Home/desktop), bất kể đang đứng ở đâu

cd ~
# giống ik chang khi gõ cd

cd /
# / là folder gốc bự nhất lớn nhất

cd .
# 1 dấu chấm folder hiện tại, dùng để đi tới

cd ..
# 2 dấu chấm thư mục cha, dùng để lùi

cd -
# quay về folder trước đó đã đứng
```

## directory
- vị trí đứng hiện

- Absolute path: đường dẫn tuyệt đối
    - cứng ngắc
    - luôn bắt đầu bằng dấu /
- Relative path: đường dẫn tương đối
    - lịnh hoạt
    - không bắt đầu từ dấu /

## pwd = print working directory
show đường dẫn đang đứng

## mkdir - make directory
dùng để tạo folder

## rm = remove
- xoá file hoặc thư mục
- không có thùng rác như máy tính cá nhân
- `-r`: recursive xoá thư mục và toàn bộ file, thư mục con bên trong
- `-f`: ép xoá
```bash
rm -rf [DIRECTORY]
```

## mv = move
```bash
mv [DIRECTORY_GOC] [DICH_DEN]
```

## cp = copy
```bash
cp [DIRECTORY_GOC] [DICH_DEN]
cp -r [DIRECTORY_GOC] [DICH_DEN]
```
- `-r`: recursive copy tất cả thư mục/folder con bên trong

## df = disk free
xem tổng dung lượng

```bash
df

df -h
# -h: human-readable
```

## du = disk usage
thường dùng để tim folder đang chiếm nhiều dung lượng
```bash
du -sh *
```

## free
xem RAM
```bash
free -h
```

## top
xem realtime

## kill
hầu như không sài
```bash
kill [PID]
# sẽ kill hợp lệ từng bước

kill -9 [PID]
# sẽ kill ép
```

## chmod
- thay đổi quyền 

- dạng số (khó nhớ)
    - 4 r: read
    - 2 w: write
    - 1 x: excute
```bash
chmod 700 [DIRECTORY]
```


- dạng chữ (dễ nhớ)
    - u: user
    - g: group
    - o: orther

    - `+`: upsert có rồi thì update, chưa có thì tạo mới
    - `-`: xoá
    - `=`: replace
```bash
chmod u=rwx,g=x,o=rx [DIRECTORY]
```
## tạo file
- 3 công cụ trình soạn thảo
    - cat: thường cài nhiều nhất, dở nhất
        - show nhanh dữ liệu trong file
    - nano: ít hơn 1 xíu, xịn nửa nửa
    - vim: ít hơn 1 xíu, rất xịn
        - chỉnh sửa nội dung

```bash
cat > admin.txt abc
# >: replace ghi đè
# >>: append thêm vào cuối
```

## cài công cụ với apt
```bash
apt update && apt install vim
```

## vim
```bash
vim [ten_file]

i 
# chế dộ insert

:wq
# lưu và thoát

:q!
# không lưu và thoát

gg
dG
# di chuyển con trỏ về đầu và xoá mọi thứ sau con trỏ
```

## CTRL + R
reverse-i-search
tìm kiếm lại những lệnh đã gõ

## grep
tìm kiếm nội dung file
```bash
grep "B" docker.conf 
```

## pipe |
- lấy out put của command bên trái làm input của command bên phải
```bash
cat  docker.conf      |   grep "B"
```

## history
- show ra lịch sử lệnh
```bash
!20
# dấu chấm than + số thứ tự lệnh trong history
```