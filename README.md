# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Tên: Phạm Trung Hiếu
Mssv:K225480106084
Lớp: 58KTPM

**Bài tập 04:**  
# KHAI THÁC N8N ĐỂ TỰ ĐỘNG ĐĂNG BÀI LÊN WORDPRESS
# 
## deadline : 23h59 ngày 25 tháng 5 năm 2026.

### SỬ DỤNG KẾT QUẢ ĐÃ LÀM Ở BÀI TẬP 3, BỔ SUNG VÀO DOCKER COMPOSE ĐỂ CÓ THÊM SERVICE 8N8:
1. SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO 1 file **docker-compose.yml** chứa: 
- Mariadb: sử dụng **image: mariadb:latest** để làm hệ quản trị csdl cho wordpress, thêm các biến môi trường: TZ: "Asia/Ho_Chi_Minh", MARIADB_ROOT_PASSWORD, MARIADB_DATABASE, MARIADB_USER, MARIADB_PASSWORD (giá trị tuỳ ý)
- Phpmyadmin: sử dụng **image: phpmyadmin:latest** để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm hết), khai báo biến môi trường: PMA_HOST: <tên service mariadb>, PMA_ARBITRARY: 1
- WordPress: sử dụng **image: wordpress:latest**, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi Phpmyadmin, khai báo biến môi trường:  WORDPRESS_DB_HOST: <tên service mariadb>, WORDPRESS_DB_NAME, WORDPRESS_DB_USER, WORDPRESS_DB_PASSWORD (giá trị theo mariadb đã khai báo)
- Cloudflared: sử dụng **image: cloudflare/cloudflared:latest** , full command và token lấy từ dashboard của cloudflare, dùng AI chuyển sang dạng docker compose
- N8n : sử dụng **image: n8nio/n8n:latest**, nhớ truyền biến môi trường WEBHOOK_URL theo sub-domain đã add router cho cloudflared tunnel (ví dụ: WEBHOOK_URL=https://k58-n8n.tdh.io.vn/ )

code file docker-compose.yml đã setup 5 service:
```
    services:
  # 1. Dịch vụ Cơ sở dữ liệu MariaDB
  mariadb:
    image: mariadb:latest
    container_name: wordpress_db
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: hieu
      MYSQL_PASSWORD: 123456
    volumes:
      - db_data:/var/lib/mysql
    restart: always

  # 2. Dịch vụ Giao diện quản trị Database phpMyAdmin
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: wordpress_pma
    environment:
      PMA_HOST: mariadb
      PMA_USER: hieu
      PMA_PASSWORD: 123456
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    restart: always

  # 3. Dịch vụ Mã nguồn mở WordPress
  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    environment:
      WORDPRESS_DB_HOST: mariadb:3306
      WORDPRESS_DB_USER: hieu
      WORDPRESS_DB_PASSWORD: 123456
      WORDPRESS_DB_NAME: wordpress_db
    volumes:
      - wp_data:/var/www/html
    depends_on:
      - mariadb
    restart: always

  # 4. Dịch vụ Tự động hóa n8n (Đã cập nhật WEBHOOK_URL theo tên miền mới)
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n_automation
    environment:
      - TZ=Asia/Ho_Chi_Minh
      - WEBHOOK_URL=https://n8n.phamtrunghieuktp.id.vn/
    volumes:
      - n8n_data:/home/node/.n8n
    ports:
      - "5678:5678"
    depends_on:
      - mariadb
    restart: always

  # 5. Dịch vụ Cloudflare Tunnel định tuyến chạy theo file config cục bộ
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflare_tunnel
    volumes:
      - /home/bt4/.cloudflare:/home/nonroot/.cloudflare
    command: tunnel --config /home/nonroot/.cloudflare/config.yml run
    depends_on:
      - wordpress
      - phpmyadmin
      - n8n
    restart: always

# Định nghĩa các phân vùng lưu trữ dữ liệu bền vững (Persistent Volumes)
volumes:
  db_data:
  wp_data:
  n8n_data:
```

2. Yêu cầu: sau khi có 5 service này trong file docker-compose.yml :
- pull các images về và chạy chúng (up -d)<img width="1484" height="461" alt="image" src="https://github.com/user-attachments/assets/565e5922-21de-455f-9a43-e136b9f05934" />
  #
- Kiểm tra các service đã running ok (ko bị restart liên tục)<img width="1485" height="371" alt="image" src="https://github.com/user-attachments/assets/bf3ced61-808d-4d2e-a545-7ee9a7db9427" />
   # #
- Cấu hình cloudflare tunnel add router để public wordpress lên sub-domain1 (dùng để truy cập wordpress)
- Cấu hình cloudflare tunnel add router để public Phpmyadmin lên sub-domain2 (dùng để truy cập phpmyadmin)
- Cấu hình cloudflare tunnel add router để public n8n này lên sub-domain3 (dùng để truy cập và cấu hình n8n)
<img width="1465" height="216" alt="image" src="https://github.com/user-attachments/assets/754da7e4-9d54-426a-af5f-07354e69ff71" />
    #
- Truy cập sub-domain2 để quan sát xem cơ sở dữ liệu chưa có bảng nào!<img width="1901" height="957" alt="image" src="https://github.com/user-attachments/assets/488c6bae-2913-4827-a15c-e3c5f1f039b5" />
    #
- Truy cập sub-domain1 để cài đặt wordpress (làm theo hướng dẫn của wordpress)<img width="1417" height="869" alt="image" src="https://github.com/user-attachments/assets/9fff9744-8eb4-4a87-8965-b69a48e84ea5" /><img width="1864" height="963" alt="image" src="https://github.com/user-attachments/assets/c2f16b8a-0248-4c31-904b-0a577f008e68" />
    #
  - Truy cập sub-domain2 để quan sát xem cơ sở dữ liệu có những bảng dữ liệu nào sau khi cài wp<img width="1840" height="947" alt="image" src="https://github.com/user-attachments/assets/8d7ce8a0-0bde-4d20-bb74-97f8f49433b1" />
    #
- Truy cập sub-domain3 để cấu hình n8n:
  + tạo tài khoản admin : nhớ điền đúng email
  + Send me a Licence key, bước này điền đủ thông tin, làm chậm sẽ thấy mục gửi License key về mail (n8n sẽ gửi email KEY cho dùng), check email để lấy KEY
  + Activate License key: vào trang chủ => SETTING (góc dưới trái) => Usage and plan => Enter activation key: paste key từ email vào đây => Activate => sẽ nhận đc thông báo (góc dưới phải) Your Registered Community Edition has been successfully activated.
<img width="1898" height="963" alt="image" src="https://github.com/user-attachments/assets/f0db1f5f-4e79-4ecd-8f9e-537e4cdaf1c4" /><img width="1920" height="971" alt="image" src="https://github.com/user-attachments/assets/5a37b7a5-b52c-4cb7-b41a-3526e74784f8" /><img width="1900" height="967" alt="image" src="https://github.com/user-attachments/assets/97dbd7a4-e172-46a7-9236-f54637a7bb11" /><img width="1890" height="954" alt="image" src="https://github.com/user-attachments/assets/5407b991-77e5-46c6-a64a-d4656eedc2d8" />
    ##
- Access Token thì lấy ở Telegram qua việc chát với @BotFather<img width="1877" height="918" alt="image" src="https://github.com/user-attachments/assets/8211c951-872d-4422-a88c-69875ed519e3" />
  ##
-Add trigger node: tìm node: Telegram => OnMessage ; cấu hình Credential: Set up Credential => cần Nhập Access Token<img width="1918" height="881" alt="image" src="https://github.com/user-attachments/assets/98407080-674e-429d-a2ed-b6ef8a1dc26f" />
  ##
-Cần chát với bot @BotFather để đẻ ra bot mới của riêng mình. bot này sẽ là nơi nhận lệnh (promt) để AI sinh html => n8n sẽ dùng html này để đăng bài lên wp<img width="1422" height="870" alt="image" src="https://github.com/user-attachments/assets/3a1bc362-8f6b-4fa8-b9e3-b1d8ebb3834f" /><img width="1834" height="834" alt="image" src="https://github.com/user-attachments/assets/cd0c4013-c8b4-48a9-a03e-9965ba002fdc" />
  ##
-Lấy API KEY tại trang<img width="1909" height="955" alt="image" src="https://github.com/user-attachments/assets/6fb8903a-36b3-49de-8a88-a5d01239a8a8" />
  ##
-Add (nối tiếp vào sau node Telegram Trigger) node: AI Google Gemini => Message a model<img width="964" height="577" alt="image" src="https://github.com/user-attachments/assets/70466fc3-89f4-492c-8496-34622576ba6b" />
  ##
-Set up Credential => cần Nhập API KEY<img width="1863" height="809" alt="image" src="https://github.com/user-attachments/assets/f675ee4f-3fbf-4a1b-91fc-2c0f904af9a5" />
  ##
- kéo thả nội dung đã chát với bot của telegram (phía bên trái) vào nội dung phần PROMPT kết quả được {{ $json.message.text }}, cần gõ thêm vào sau {{ $json.message.text }} để promt dài hơn : vd ({{ $json.message.text }}. Kết quả sinh ra ở định dạng HTML+CSS để tôi dùng HTML+CSS này tạo bài viết cho wordpress.)<img width="1871" height="816" alt="image" src="https://github.com/user-attachments/assets/665930cb-6f85-4865-a789-f4aeb9c68122" />
  ##
- Turn on Output Content as JSON : để kết quả trả về dạng json<img width="658" height="336" alt="image" src="https://github.com/user-attachments/assets/ecbe81cb-29da-41d6-bc9e-ff08bcc500e2" />
  ##
- Add (nối tiếp vào sau node Message a model) node: Code in JavaScript<img width="1458" height="430" alt="image" src="https://github.com/user-attachments/assets/46c6e6e6-3a6d-4019-80e5-15510574e3da" />
  ##
-Code js ở dạng này, có thể phải thay đổi tuỳ theo json AI trả về.<img width="1869" height="823" alt="image" src="https://github.com/user-attachments/assets/d816c64c-3862-4263-853f-f0e75da8c278" />
  ##
- Add (nối tiếp vào sau node Code in JavaScript) node: WordPress => Create a Post<img width="1384" height="430" alt="image" src="https://github.com/user-attachments/assets/0ad35fcd-3dda-4de0-ad42-77cbf9c940c9" />
  ##
- vào mục Tài Khoản => chọn user đã tạo lúc setup wordpress => Mật khẩu ứng dụng => Nhập n8n và bấm "Thêm mật khẩu ứng dụng" => copy chuỗi 24 kí tự : Đây là mật khẩu ứng dụng => paste vào mục Password của n8n Credential<img width="1914" height="973" alt="image" src="https://github.com/user-attachments/assets/61887eb5-474f-4f11-ab98-ef366b9af921" /><img width="1875" height="833" alt="image" src="https://github.com/user-attachments/assets/6122130a-a964-4c3f-b5ad-3362efb7ba5d" />
  ##
- Cấu hình node Create a Post: bấm nút Execute previous nodes để thấy trường giá trị của node trước trả về, kéo nội dung phần title (bên trái) vào trường title, tương tự kéo nội dung content vào content
Add field (Thêm thuộc tính): Status == Publish<img width="1236" height="838" alt="image" src="https://github.com/user-attachments/assets/09f5a03e-02c6-41c2-9ed4-1ee737c5eda7" />
  ##
- Turn on Output Content as JSON : để kết quả trả về dạng json<img width="582" height="454" alt="image" src="https://github.com/user-attachments/assets/0db23bac-10a7-4253-9edb-d0181558bb68" />
  ##
- PUBLISH flow (góc trên phải) Nút này thực hiện việc xuất bản flow <=> flow sẽ tự động thực thi khi thoả mãn điều kiện trigger<img width="1902" height="932" alt="image" src="https://github.com/user-attachments/assets/b2431220-8c06-4bf0-a06c-e02ef77f1bd5" />
  ##
- nội dung chát được tự động gửi tới node Telegram trigger => Gửi tới Google Gemini Message a model (bản chất là gửi Prompt) : Nhận về json kết quả của Prompt => Gửi sang node Code in JavaScript để tách tiêu đề và nội dung => gửi đến node WordPress để Create a Post(đăng bài) với tiêu đề và nội dung từ node trước gửi sang.<img width="1116" height="200" alt="image" src="https://github.com/user-attachments/assets/9334939f-0d61-447d-8fce-27cf96174fb7" /><img width="1626" height="537" alt="image" src="https://github.com/user-attachments/assets/7bd55eb3-8474-47b1-8104-82039529c6b2" />
  ##
- f5 wordpress để thấy bài viết mới đã lên sóng.<img width="1894" height="538" alt="image" src="https://github.com/user-attachments/assets/7402b52c-9453-474e-a995-2dad44ce315e" /><img width="1893" height="955" alt="image" src="https://github.com/user-attachments/assets/0a564ad0-6104-4430-a690-db9cf5a78bc4" />

    ###
==> Nhận xét kết quả: THÀNH QUẢ ĐẠT ĐƯỢC TRONG BÀI TẬP LỚN
Làm chủ công nghệ đóng gói Container (Docker & Docker Compose): Triển khai và tối ưu hóa thành công hệ sinh thái microservices gồm 5 dịch vụ (WordPress, MariaDB, phpMyAdmin, n8n, Cloudflare Tunnel) vận hành đồng bộ và ổn định trên môi trường Ubuntu.

Làm chủ hạ tầng mạng và định tuyến an toàn (Cloudflare Tunnel): Đưa thành công toàn bộ hệ thống nội bộ ra Internet toàn cầu thông qua giải pháp kết nối bảo mật bằng file cấu hình tĩnh config.yml, ánh xạ chính xác các dịch vụ ngầm về hệ thống sub-domain:

wp.phamtrunghieuktp.id.vn (Ứng dụng WordPress)

pma.phamtrunghieuktp.id.vn (Trình quản trị Cơ sở dữ liệu)

n8n.phamtrunghieuktp.id.vn (Hệ thống tự động hóa)

Xây dựng hoàn chỉnh hệ thống Tự động hóa tích hợp AI: Thiết lập thành công luồng công việc (Workflow) tự động hóa nâng cao trên mã nguồn mở n8n. Hệ thống tự động bắt tín hiệu (Trigger) khi có tin nhắn từ Telegram, đẩy dữ liệu qua Google Gemini AI để sinh bài viết chuẩn SEO, bóc tách và chuẩn hóa dữ liệu bằng JavaScript, sau đó tự động xuất bản bài viết dưới dạng HTML/CSS chuyên nghiệp lên WordPress.





#




















 

























