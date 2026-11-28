# ASP-CORE — CineBook

## Mục tiêu

CineBook là ứng dụng web ASP.NET Core MVC phục vụ bài tập cá nhân, mô phỏng website xem danh sách phim và đặt mua vé. Người dùng có thể xem thông tin phim, thêm phim vào giỏ hàng, nhập thông tin liên hệ để hoàn tất đơn hàng và nhận email xác nhận. Ứng dụng hiện chưa quản lý suất chiếu hoặc sơ đồ/chọn ghế.

## Công nghệ

- .NET 10 / ASP.NET Core MVC và Razor Views
- Entity Framework Core 10 với SQL Server
- ASP.NET Core Identity cho đăng ký và đăng nhập
- Session để lưu giỏ hàng
- Bootstrap và CSS tùy chỉnh cho giao diện responsive
- SMTP Gmail để gửi email đơn hàng (cần cấu hình riêng)

## Chức năng chính

- Xem danh sách, thông tin chi tiết phim; quản lý phim và thể loại.
- Tải poster phim lên thư mục `wwwroot/images`.
- Thêm phim vào giỏ hàng, xem và xóa sản phẩm trong giỏ.
- Nhập thông tin liên hệ và tạo hóa đơn cùng chi tiết hóa đơn.
- Gửi email thông báo đơn hàng nếu đã cấu hình SMTP.
- Đăng ký, đăng nhập và đăng xuất bằng ASP.NET Core Identity.

## Cấu trúc khi đặt trong repository

```text
ASP-CORE/
├── README.md
├── SourceCode/
│   └── MvcMovie_Core/
│       └── 31241021696_VuHaPhiYen/
│           ├── Areas/                  # Trang Identity
│           ├── Controllers/
│           ├── Data/                   # ApplicationDbContext
│           ├── Migrations/             # EF Core migrations
│           ├── Models/
│           ├── Views/
│           ├── wwwroot/                # CSS, JavaScript, poster
│           ├── appsettings.example.json
│           ├── Program.cs
│           └── 31241021696_VuHaPhiYen.csproj
├── Report/
│   └── BaiTap_CaNhan_ASP_CORE_LMS.docx
└── images/                             # Ảnh minh chứng
```

`Report/` và `images/` dùng để chứa báo cáo, ảnh minh chứng khi các tệp này sẵn sàng. Không đưa `bin/`, `obj/`, `publish/`, cơ sở dữ liệu cục bộ hoặc tệp cấu hình có thông tin đăng nhập lên repository.

## Yêu cầu

- .NET 10 SDK
- SQL Server có thể truy cập từ máy chạy ứng dụng
- Công cụ `dotnet-ef` phiên bản 10 nếu cần cập nhật database bằng dòng lệnh

Kiểm tra SDK:

```powershell
dotnet --list-sdks
```

Cài công cụ EF nếu máy chưa có:

```powershell
dotnet tool install --global dotnet-ef --version 10.0.15
```

## Cấu hình database và email

Mở terminal tại thư mục dự án:

```powershell
Set-Location .\SourceCode\MvcMovie_Core\31241021696_VuHaPhiYen
```

Ứng dụng đọc connection string từ khóa `ConnectionStrings:DefaultConnection`. Cấu hình bằng User Secrets thay vì ghi thông tin đăng nhập vào `appsettings.json`:

`appsettings.example.json` chỉ chứa giá trị mẫu, không phải cấu hình để chạy trực tiếp. Không đổi tên file mẫu thành `appsettings.json` để lưu thông tin đăng nhập.

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=<sql-server>;Database=<database>;User Id=<user>;Password=<password>;TrustServerCertificate=True;"
```

Thay các phần trong dấu `<...>` bằng thông tin SQL Server của bạn. Với SQL Server dùng Windows Authentication, có thể dùng connection string phù hợp với môi trường, ví dụ:

```text
Server=localhost;Database=CineBookDb;Trusted_Connection=True;TrustServerCertificate=True;
```

Để tính năng gửi email hoạt động, cấu hình địa chỉ Gmail và **App Password** bằng User Secrets. Không dùng hoặc commit mật khẩu Gmail thông thường:

```powershell
dotnet user-secrets set "Email:Address" "your-email@example.com"
dotnet user-secrets set "Email:AppPassword" "<gmail-app-password>"
```

User Secrets chỉ dùng cho môi trường phát triển trên máy cá nhân. Khi triển khai, dùng biến môi trường hoặc dịch vụ quản lý secrets của môi trường hosting.

## Khôi phục package, cập nhật database và chạy

Thực hiện từ thư mục dự án:

```powershell
dotnet restore
dotnet ef database update
dotnet run
```

`database update` áp dụng các migration hiện có và tạo/cập nhật schema SQL Server. SQL Server phải chạy và connection string phải hợp lệ trước khi thực hiện lệnh này. Sau khi ứng dụng khởi động, mở URL được in trong terminal; trang phim là route mặc định.

## Bảo mật khi đưa mã nguồn lên GitHub

- Không commit `appsettings.json` hoặc bất kỳ tệp nào chứa mật khẩu, connection string có thông tin đăng nhập, Gmail App Password hay khóa bí mật.
- Không commit `app.db`, thư mục `bin/`, `obj/`, `publish/` hoặc các tệp build/tạm.
- Dùng User Secrets trong phát triển và biến môi trường/secret manager khi triển khai.
- Nếu thông tin đăng nhập từng được đưa lên GitHub, hãy đổi/thu hồi thông tin đó ngay cả khi đã xóa khỏi tệp.
