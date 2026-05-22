# Avoiding Truck Game

Avoiding Truck Game là game 2D đơn giản viết bằng C++ sử dụng thư viện WinBGIm/BGI. Người chơi điều khiển xe di chuyển sang trái/phải để né các xe tải đang chạy tới, ăn thêm mạng và sử dụng rocket để phá xe địch.

## Tính năng chính

- Menu bắt đầu, màn hình hướng dẫn và màn hình chơi game.
- Điều khiển xe bằng phím mũi tên trái/phải.
- Nhiều loại xe địch với tốc độ và điểm số khác nhau.
- Hệ thống điểm, mạng sống và tăng tốc độ theo thời gian.
- Vật phẩm hồi mạng.
- Rocket để phá xe địch.
- Màn hình Game Over với lựa chọn hồi sinh, thoát hoặc quay lại menu.

## Công nghệ sử dụng

- C++
- WinBGIm/BGI Graphics
- Embarcadero Dev-C++ 6.3
- TDM-GCC 9.2.0 32-bit Release
- Windows API để bắt phím qua `GetAsyncKeyState`

## Cấu trúc project

```text
Avoiding_Truck_Game/
├── BGI/
│   ├── graphics.h
│   ├── libbgi.a
│   └── winbgim.h
├── main.cpp
├── Makefile.win
├── Project1.dev
├── README.md
└── .gitignore
```

Trong đó:

- `main.cpp`: chứa toàn bộ source code của game.
- `BGI/`: chứa các file thư viện WinBGIm/BGI cần cho project.
- `Project1.dev`: file project dùng để mở bằng Embarcadero Dev-C++.
- `Makefile.win`: file build được Dev-C++ tạo tự động.

## Yêu cầu môi trường

Khuyến nghị sử dụng đúng môi trường sau để tránh lỗi thư viện đồ họa:

- Windows
- Embarcadero Dev-C++ 6.3
- Compiler: TDM-GCC 9.2.0 32-bit Release
- Thư viện WinBGIm/BGI

## Hướng dẫn setup bằng Embarcadero Dev-C++

### Bước 1: Clone hoặc tải project

Clone repo về máy:

```bash
git clone https://github.com/<your-username>/Avoiding_Truck_Game.git
cd Avoiding_Truck_Game
```

Hoặc tải file ZIP từ GitHub rồi giải nén.

### Bước 2: Chuẩn bị thư viện BGI

Trong project đã có thư mục `BGI/` gồm:

- `graphics.h`
- `winbgim.h`
- `libbgi.a`

Nếu Dev-C++ chưa nhận thư viện BGI, copy các file này vào thư mục cài đặt Dev-C++.

Copy:

```text
BGI/graphics.h
BGI/winbgim.h
```

vào thư mục `include` của Dev-C++, ví dụ:

```text
C:\Program Files (x86)\Embarcadero\Dev-Cpp\TDM-GCC-64\include
```

Copy:

```text
BGI/libbgi.a
```

vào thư mục `lib` của compiler, ví dụ:

```text
C:\Program Files (x86)\Embarcadero\Dev-Cpp\TDM-GCC-64\x86_64-w64-mingw32\lib32
```

Đường dẫn thực tế có thể khác tùy nơi bạn cài Dev-C++.

### Bước 3: Chọn compiler 32-bit

Mở Embarcadero Dev-C++ và chọn compiler:

```text
TDM-GCC 9.2.0 32-bit Release
```

Project này dùng BGI bản 32-bit, vì vậy nên build bằng compiler 32-bit để tránh lỗi link thư viện.

### Bước 4: Cấu hình linker

Trong Dev-C++:

```text
Tools -> Compiler Options...
```

Tick chọn:

```text
Add the following commands when calling the linker
```

Thêm dòng sau vào linker options:

```text
-lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

Các thư viện này cần thiết để chương trình dùng được `graphics.h` và WinBGIm trên Windows.

### Bước 5: Mở project

Mở file:

```text
Project1.dev
```

bằng Embarcadero Dev-C++.

Nếu không dùng file project, bạn cũng có thể mở trực tiếp `main.cpp`, nhưng nên mở `Project1.dev` để Dev-C++ nhận đúng cấu hình project.

### Bước 6: Build project

Trong Dev-C++ chọn:

```text
Execute -> Compile
```

hoặc nhấn phím tắt:

```text
F9
```

Nếu build thành công, Dev-C++ sẽ tạo file chạy:

```text
Project1.exe
```

### Bước 7: Chạy game

Trong Dev-C++ chọn:

```text
Execute -> Run
```

hoặc nhấn:

```text
F10
```

Bạn cũng có thể chạy trực tiếp file `Project1.exe` sau khi build xong.

## Cách chơi

### Menu chính

Khi mở game, màn hình menu sẽ hiển thị các lựa chọn:

- `S`: bắt đầu game.
- `I`: xem hướng dẫn.
- `ESC`: thoát game.

### Điều khiển trong game

- Phím mũi tên trái: di chuyển xe sang trái.
- Phím mũi tên phải: di chuyển xe sang phải.
- `S`: quay lại menu / bắt đầu lại.
- `P`: tạm dừng game.

### Luật chơi

- Né các xe tải đang chạy từ trên xuống.
- Nếu va chạm xe địch, bạn mất 1 mạng.
- Game bắt đầu với 3 mạng.
- Khi mạng về 0, game hiển thị Game Over.
- Ăn chấm đỏ trên đường để hồi mạng, tối đa 3 mạng.
- Ăn rocket để bắn phá xe địch.

### Cách tính điểm

Khi né xe thành công và xe địch đi qua màn hình, bạn được cộng điểm:

- Xe đỏ: 5 điểm.
- Xe xanh dương: 3 điểm.
- Xe vàng: 1 điểm.
- Xe xanh lá: 3 điểm.

Tốc độ game sẽ tăng dần khi người chơi đạt thêm điểm hoặc vượt qua một số xe địch.

## Luồng hoạt động của chương trình

```text
main()
└── initgraph()
    └── Start()
        ├── S -> Play()
        │   ├── Vẽ background, đường, xe người chơi, xe địch, item
        │   ├── Bắt phím điều khiển
        │   ├── Kiểm tra va chạm
        │   ├── Cập nhật điểm, mạng, tốc độ
        │   └── Hiển thị Game Over khi hết mạng
        ├── I -> Intr()
        │   └── I -> quay lại menu
        └── ESC -> thoát game
```

## Lỗi thường gặp

### Lỗi không tìm thấy `graphics.h`

Nguyên nhân: Dev-C++ chưa có file header BGI trong thư mục `include`.

Cách xử lý: copy `graphics.h` và `winbgim.h` từ thư mục `BGI/` vào thư mục `include` của Dev-C++.

### Lỗi linker liên quan đến BGI

Ví dụ lỗi có dạng không tìm thấy hàm đồ họa hoặc không link được `libbgi.a`.

Cách xử lý:

1. Kiểm tra `libbgi.a` đã được copy vào thư mục `lib32` chưa.
2. Kiểm tra linker options đã có dòng sau chưa:

```text
-lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

3. Đảm bảo đang dùng compiler 32-bit.

### Build được nhưng chạy không đúng

Hãy thử clean và build lại project:

```text
Execute -> Rebuild All
```

## Ghi chú khi đưa project lên GitHub

Repo có file `.gitignore` để bỏ qua các file sinh ra khi build như:

- `*.exe`
- `*.o`
- `*.obj`
- file tạm của IDE hoặc hệ điều hành

Source code, project config và thư viện BGI trong thư mục `BGI/` vẫn được giữ lại để người khác có thể setup và build project.
