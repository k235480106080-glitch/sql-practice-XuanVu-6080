1. Cài đặt SQL Server 2025, phiên bản Developer
<img width="1366" height="768" alt="{A88155C3-CB9A-44C4-8832-A48DCE289024}" src="https://github.com/user-attachments/assets/81ffd7ab-282c-4221-818e-4cf333cd1429" />
<img width="1366" height="768" alt="{956DF668-6C0A-4903-9F19-4C0A4B73C25E}" src="https://github.com/user-attachments/assets/48bd953e-8323-4e56-8615-4e2439201fad" />
<img width="1366" height="768" alt="{87CF0E06-CDAA-46D4-8A0B-C20F78B1305D}" src="https://github.com/user-attachments/assets/7bb5d4bf-017e-4c68-88ee-52aa4c008654" />
2. Cấu hình cho SQL Server làm việc ở cổng động (Dynamic Port)
<img width="1366" height="768" alt="{188821D6-B528-45BD-BD30-C3F8524F6E4B}" src="https://github.com/user-attachments/assets/a52d29c8-bcc8-44f8-ba41-8a255520b4e3" />
<img width="1366" height="768" alt="{8757E4FF-0746-47A6-89C1-E0505988D6D8}" src="https://github.com/user-attachments/assets/16ebb5dc-7e9b-4f59-bbab-7ab882eb6f8e" />
3. Kiểm tra xem service SQL Server có đang running và mở đúng cổng
<img width="1366" height="768" alt="{D47A2A38-E1FC-4570-B4D1-C68CFC5C08FA}" src="https://github.com/user-attachments/assets/fcf21dcf-c282-4da1-9e3f-e4450ff3269d" />
4. Cài đặt SQL Server Management Studio
<img width="1366" height="768" alt="{C3ACDDA0-F643-4B7C-A6EC-A7F639EA3FFE}" src="https://github.com/user-attachments/assets/2aeb3208-9b0f-4b56-b5bf-647c43951321" />
5. Chạy phần mềm ssms để Đăng nhập vào SQL Server bằng 2 cách: Windows Authentication và SQL Server Authentication.
<img width="1366" height="768" alt="{A8719578-7671-40E0-9325-777AC81B3573}" src="https://github.com/user-attachments/assets/009e338b-2434-4808-8811-9a46fc51e33a" />
<img width="1366" height="768" alt="{203C2C09-BF4E-43E9-AA86-8BFE14B6ECD2}" src="https://github.com/user-attachments/assets/4ca2a9a4-e854-41e3-8dbe-d29136ed02b9" />
6. Tạo cơ sở dữ liệu mới (create database) với tên tuỳ ý, chọn Path (nơi lưu trữ db) cho file lưu dữ liệu và file lưu log ở ổ đĩa khác với ổ C. mở path đã chọn xem 2 file đã tạo ra.
<img width="1366" height="768" alt="{0C4EB15C-F835-44B9-B17E-3348AFDD5737}" src="https://github.com/user-attachments/assets/542c519b-8bdd-44c1-8439-11d7c059f0bf" />
7. Tạo bảng dữ liệu (create and design table) với tên bảng tuỳ ý
<img width="1366" height="768" alt="{0930B78B-96F4-44E1-9F35-5304B4518052}" src="https://github.com/user-attachments/assets/4b75f91f-f8f8-4192-aac8-420137fec1d1" />
8. Import dữ liệu từ file mẫu vào trong bảng vừa tạo.
<img width="1365" height="768" alt="{D338F538-71C7-4A5E-9860-706D2AC50B2C}" src="https://github.com/user-attachments/assets/f1906737-9fa3-46ef-b97b-ab5357601f87" />
<img width="1366" height="768" alt="{F6B5EB7A-5B7F-4453-AB59-B0DC17988B05}" src="https://github.com/user-attachments/assets/a5df2081-cc05-4bbd-ae1b-55c1e06b620d" />
9. Gõ lệnh để kiểm tra xem số dòng của bảng dữ liệu sau khi import, kết quả ok sẽ khoảng 12020 dòng.
<img width="1366" height="768" alt="{F2C31F2F-B170-4ABC-8C1B-D7556A225ACE}" src="https://github.com/user-attachments/assets/9f7820d9-b8e2-4220-aae1-45898510d3a3" />
10. Thêm thông tin cá nhân của sinh viên 
<img width="1366" height="768" alt="{FF0887FC-E9F9-422E-B894-7E008345D118}" src="https://github.com/user-attachments/assets/4575879a-9026-4731-ac41-25ea1308b9c2" />
11. Gõ lệnh để cập nhật(update) trường noisinh thành 'Sao Hoả' cho những dòng có noisinh và diachi đều là NULL.
<img width="1366" height="768" alt="{C4D2B1C3-5DFC-4303-A5CD-5D39ECA8EFC5}" src="https://github.com/user-attachments/assets/ee5640ac-f407-45e4-b30d-a311c26add74" />
12. Tạo bảng SaoHoa gồm những sinh viên có nơi sinh ở 'Sao Hoả', keyword gợi ý: sử dụng 1 câu lệnh: SELECT + INTO
<img width="1366" height="768" alt="{E222F0D8-B177-41E9-A976-44D9623E13FC}" src="https://github.com/user-attachments/assets/0e097e5f-8108-42cc-998a-234b2adde906" />
13. Gõ lệnh xoá (delete) trong bảng SaoHoa những sinh viên cùng họ với em, em họ Trần thì xoá những sv họ Trần.
<img width="1366" height="768" alt="{A9802EAF-F109-436C-8189-E7C860F2587F}" src="https://github.com/user-attachments/assets/372e051f-1d08-4ea1-bec5-e3be9293bc7a" />
14. Xuất toàn bộ kết quả của các bước 6,7,8,9,10,11,12,13 ra file dulieu.sql , keyword gợi ý: sử dụng tính năng GEN SCRIPT struct+data cho database
<img width="1366" height="768" alt="{92BE0D5C-DEBB-4271-B994-26D2D9462D52}" src="https://github.com/user-attachments/assets/15a4d524-76d8-4102-ac0e-9f93899ec1eb" />
<img width="1366" height="768" alt="{3FBA5705-1F1A-4806-B302-660314CD1C5F}" src="https://github.com/user-attachments/assets/76b3101b-9ea4-46d4-ba19-18ed07d7e5a4" />
15.Xoá csdl đã tạo, sau khi xoá thành công, kiểm tra tại path (path chọn ở bước 6) xem còn tồn tại 2 file của bước 6 không 
<img width="1366" height="768" alt="{428A36A2-1D25-478B-AB97-0A0913795343}" src="https://github.com/user-attachments/assets/35b190f8-3075-4cab-9d0d-9bd4d58d87ef" />
<img width="1366" height="768" alt="{0186B4E7-E764-42FB-BC60-35094EF09C0B}" src="https://github.com/user-attachments/assets/f0864c8d-26e6-4cee-85cf-e546b07cffc5" />
<img width="1366" height="768" alt="{3C79F11B-5E0B-49EE-BDDB-FB2E063E191C}" src="https://github.com/user-attachments/assets/e80fd188-10e5-4445-9bcf-ff27bb30b857" />
16. Phục hồi và kiểm chứng kết quả 
