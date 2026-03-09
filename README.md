* 23716711 - Nguyễn Quốc Đăng
* Tech stack: 
   - FastAPI (Backend API)
   - JavaScript / HTML / CSS (Frontend)
   - SQLite (Database)
   - SQLAlchemy (ORM)
  * Tool:
    - VS Code
  * Log:
part 1:
1. Prompt AI tạo web app quản lý sinh viên với các chức năng:
   - Add student
   - Edit student
   - Delete student
   - List students

2. AI tạo backend bằng FastAPI và database SQLite.

3. Tạo bảng Student gồm các trường:
   student_id, name, birth_year, major, gpa.

4. Xây dựng giao diện web hiển thị bảng sinh viên và form thêm sinh viên.\
   
part 2:
6. Test API:
   - POST /students
   - GET /students
   - PUT /students/{id}
   - DELETE /students/{id}

1. Thêm bảng Class:
   class_id, class_name, advisor.

2. Cập nhật bảng Student:
   thêm class_id để liên kết với Class.

3. Thêm chức năng:
   - Search student by name
   - Statistics:
        + total students
        + average GPA
        + number of students by major

4. Thêm chức năng Export dữ liệu ra CSV.

5. Cập nhật UI để hiển thị class của sinh viên.

Cách chạy:
với mỗi phiên bản lần lượt :
B1: vào thư mục backend -> mở cmd -> chạy lệnh : 'uvicorn main:app --reload'
B2: vào thư mục frontend -> chạy index.html
B3: Test các chức năng có trong giao diện
