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
<img width="1366" height="768" alt="{42F9BC4D-ED2C-43AE-8410-8A7072693C20}" src="https://github.com/user-attachments/assets/68aaf93c-0c0d-4531-b64f-ffca11415acc" />
8. Import dữ liệu từ file mẫu vào trong bảng vừa tạo.
<img width="1366" height="768" alt="{4135A216-6380-43C7-8F75-6E55FD00F4C9}" src="https://github.com/user-attachments/assets/72042ce8-c0db-444c-902e-60e89c285995" />
9. Gõ lệnh để kiểm tra xem số dòng của bảng dữ liệu sau khi import, kết quả ok sẽ khoảng 12020 dòng.
<img width="1366" height="768" alt="{D6DC5B3D-EA50-4921-B99A-085743FB3FF3}" src="https://github.com/user-attachments/assets/fbfc3917-0b79-4766-b049-5e1b2e4533bf" />
10. Thêm thông tin cá nhân của sinh viên 
<img width="1366" height="768" alt="{1660E5EC-2473-4657-87B5-2517CE1A5F52}" src="https://github.com/user-attachments/assets/82dbbaea-2f3a-46a6-a7dc-2237a0254c42" />  
11. Gõ lệnh để cập nhật(update) trường noisinh thành 'Sao Hoả' cho những dòng có noisinh và diachi đều là NULL.
<img width="1366" height="768" alt="{5B314DD1-ABD6-4EF5-8A4C-BB5D191DA1B5}" src="https://github.com/user-attachments/assets/1fb0e48a-de07-403c-9126-c7cf5c446032" />  
12. Tạo bảng SaoHoa gồm những sinh viên có nơi sinh ở 'Sao Hoả', keyword gợi ý: sử dụng 1 câu lệnh: SELECT + INTO
<img width="1366" height="768" alt="{3867D797-A7F3-4C01-A7BE-2FE65EDB2E4C}" src="https://github.com/user-attachments/assets/b399ed77-cb36-4f49-87fd-ee3c00063338" />
<img width="1366" height="768" alt="{9DEE3D1B-DE71-404B-877D-69CD3FCB1750}" src="https://github.com/user-attachments/assets/08dd81d3-1501-4c62-bf59-806dbc0517c6" />
13. Gõ lệnh xoá (delete) trong bảng SaoHoa những sinh viên cùng họ với em, em họ Trần thì xoá những sv họ Trần.
<img width="1366" height="768" alt="{0D05CD78-B9ED-4D6D-B867-662CC8D6E6ED}" src="https://github.com/user-attachments/assets/faff3a98-be79-4e93-bd0b-1d3a0ac7a887" />
<img width="1366" height="768" alt="{9C8F9305-0F24-4309-AC6D-F102A80D5E27}" src="https://github.com/user-attachments/assets/3c5ebee4-57d8-4fad-91f0-73abb48696a9" />
14. Xuất toàn bộ kết quả của các bước 6,7,8,9,10,11,12,13 ra file dulieu.sql , keyword gợi ý: sử dụng tính năng GEN SCRIPT struct+data cho database
<img width="1366" height="768" alt="{F3E5C133-CA92-4408-957E-4399DE5E067F}" src="https://github.com/user-attachments/assets/50129aed-3f0d-4c62-b9e5-b343ae7c916f" />
<img width="1366" height="768" alt="{9BA7F046-A12E-4B6D-94E0-D7DFC15EB625}" src="https://github.com/user-attachments/assets/6fbcac8c-1314-429e-8c70-19e9be2053f6" />
15.Xoá csdl đã tạo, sau khi xoá thành công, kiểm tra tại path (path chọn ở bước 6) xem còn tồn tại 2 file của bước 6 không 
<img width="1366" height="768" alt="{E5714389-F999-462B-99E9-EA2BAAB054E2}" src="https://github.com/user-attachments/assets/a81186c5-4667-41a8-bb7c-eebec0f578fa" />
<img width="1366" height="768" alt="{3B3256B1-AE74-40AB-B84E-9A87B7D654CD}" src="https://github.com/user-attachments/assets/2d032401-88aa-4ec3-86df-4ad5226382e6" />
16. Phục hồi và kiểm chứng kết quả 
<img width="1366" height="768" alt="{92131439-989E-4E13-9034-C1F5A051C35A}" src="https://github.com/user-attachments/assets/eaa26409-9524-4658-badc-e0cbb57eedf1" />
17. Upload và hoàn thiện báo cáo
<img width="1366" height="768" alt="{661397E4-A930-407A-8650-D8ED97427C37}" src="https://github.com/user-attachments/assets/2ae63842-ab20-4e62-b039-c37d5a63c414" />




