# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Nguyễn Đức Anh  Mã sinh viên: B25DTCN220

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Hai mã xóa nằm liền nhau; mã xóa ở cuối; xóa hết hoặc bảng tin rỗng | test_em_remove_all_consecutive, test_em_remove_all_tail, test_em_remove_all_all_match_and_empty | Đỏ (AssertionError: assert 1 == 2; AttributeError: NoneType object has no attribute next) | sửa | Dòng prev = prev.next chạy cả khi vừa xóa khiến bỏ sót phần tử sau và làm prev thành None khi xóa cuối; đưa prev = prev.next vào nhánh else và cập nhật board.tail = prev sau vòng lặp | Xanh |
| `count_with_prefix` | 1 phần tử khớp hoặc không khớp, prefix rỗng, không làm đổi bảng tin | test_em_count_with_prefix_edges | Xanh | giữ | Không có lỗi, giữ nguyên | Xanh |
| `oldest` | Bảng tin rỗng (tail là None) | test_em_oldest_empty | Đỏ (AttributeError: NoneType object has no attribute value) | sửa | Dòng return board.tail.value chưa kiểm tra trường hợp rỗng; thêm kiểm tra nếu board.tail là None thì trả về None | Xanh |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 9 passed

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

Các test có sẵn chỉ thử các trường hợp thông thường và không kiểm tra lại tail sau khi xóa. Những tình huống biên như hai mã trùng nằm cạnh nhau, xóa phần tử cuối hoặc bảng tin rỗng chưa được kiểm tra nên lỗi bị lọt qua.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: Kiểm tra các trường hợp biên của remove_all, count_with_prefix, oldest trong ai_bang_tin.py.
- Chỗ không đồng ý và bằng chứng: AI báo cả 3 hàm đều ổn vì 4 test có sẵn đều xanh, nhưng khi thêm test_em_remove_all_consecutive, test_em_remove_all_tail và test_em_oldest_empty thì cả 3 đều báo đỏ.
