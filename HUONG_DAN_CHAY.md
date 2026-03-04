# Hướng dẫn chạy project VT_EcoStorage

## Yêu cầu hệ thống

- **JDK 17** (project cấu hình Java 17 trong `pom.xml`)
- **Maven** 3.6+
- **Node.js** 18+ (để chạy frontend)
- **Oracle Database** (backend dùng Oracle, port 1522)

---

## 1. Cấu hình cơ sở dữ liệu

Backend kết nối Oracle theo `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:oracle:thin:@localhost:1522/ORCL
spring.datasource.username=appuser
spring.datasource.password=123456
```

- Cần **Oracle** chạy tại `localhost:1522`, database **ORCL**.
- Tạo user **appuser** / password **123456** (hoặc sửa lại trong `application.properties` cho đúng).
- JPA đang dùng `spring.jpa.hibernate.ddl-auto=update` nên bảng sẽ tự tạo/cập nhật khi chạy lần đầu.

Nếu bạn dùng Oracle khác (port/SID/user/pass), chỉ cần sửa 3 dòng trên trong `application.properties`.

---

## 2. Chạy Backend (Spring Boot)

Mở terminal tại thư mục **VT_EcoStorage** (cùng cấp với `pom.xml`):

```bash
cd d:\Nhom15\VT_EcoStorage
mvn clean spring-boot:run
```

- Backend chạy tại: **http://localhost:9990**
- Khi thấy log dạng `Started VtEcoStorageApplication` là chạy thành công.
- Nếu lỗi kết nối Oracle, kiểm tra lại Oracle đã chạy và đúng user/pass/sid/port.

---

## 3. Chạy Frontend (Vue + Vite)

Mở terminal mới, vào thư mục webapp:

```bash
cd d:\Nhom15\VT_EcoStorage\src\main\webapp
npm install
npm run dev
```

- Frontend chạy tại: **http://localhost:9980**
- Frontend gọi API tại **http://localhost:9990** (đã cấu hình trong `service.config.ts`).

---

## 4. Truy cập ứng dụng

- Mở trình duyệt: **http://localhost:9980**
- Đăng nhập (tùy project đã seed user hay chưa – nếu chưa có user thì cần tạo hoặc bổ sung script/data khởi tạo).

---

## Lưu ý

- **Java version**: Project khai báo Java 17. Nếu dùng JDK 24 có thể chạy được nhưng nên dùng JDK 17 để tránh lỗi lệch phiên bản.
- **Oracle bắt buộc**: Backend không chạy được nếu chưa có Oracle đúng cấu hình.
- Chạy **backend trước**, sau đó chạy **frontend** để đăng nhập và dùng app bình thường.
