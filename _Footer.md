# BÁO CÁO BÀI TẬP NHÓM LAB01
## CÁC CƠ CHẾ ĐIỀU KHIỂN TRUY CẬP
### Các thành viên:
+ Ngô Tiến Dũng: 1412105
+ Huỳnh Quang Dự: 1412114
+ Thai Quỳnh Nhi: 1312404

### 1. Phần 1412105
#### a. Cơ chế DAC
> Yêu cầu: Giám đốc được phép xem thông tin dự án gồm (mã dự án, tên dự án, kinh phí, tên phòng chủ trì, tên nhánh chủ trì, tên trưởng dự án và tổng chi).

> Nội dung:

    B1: Tạo 1 view dùng để truy vấn các dữ liệu theo yêu cầu.

    CREATE VIEW Projects_DirectorView AS

    SELECT Projects.ProjectID, Projects.ProjectName, Department.DepartmentName, Branch.BranchName, Employee.EmployeeName, Projects.FUND

    FROM Projects

    left outer join Department

    ON Department.DepartmentID = Projects.HoldingDepartment and Department.Branch = Projects.Branch

    left outer join Branch

    ON Branch.BranchID = Projects.Branch

    left outer join Employee

    ON Employee.EmployeeID = Projects.ProjectManager;

    B2: Grant view đến role đã được tạo cho giám đốc.

    grant select on Projects_DirectorView to Director;

#### b. Cơ chế VPD
> Yêu cầu: Trưởng dự án chỉ được phép đọc, ghi thông tin chi tiêu của dự án mình quản lý 

>Nội dung:

    B1: Tạo 1 function để lấy vị từ của user đang truy cập bằng sys_context('USERENV', 'CURRENT_USER').

    acc:= SYS_CONTEXT('USERENV', 'SESSION_USER');

    return 'projectmanager = '''||acc||'''';

    B2: Tạo 1 policy với các đối tựng bằng hàm DBMS_RLS.ADD_POLICY



