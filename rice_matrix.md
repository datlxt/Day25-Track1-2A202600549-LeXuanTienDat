# Day 25 - RICE Matrix

## Product Context

**Product:** RicePilot  
**One-line:** Nen tang giup hop tac xa va nha may gao quan ly du lieu mua vu, du bao san luong, theo doi don hang va phoi hop thu mua trong mot noi lam viec.

**Muc tieu Day 25:** Chon 5 sang kien uu tien nhat cho MVP, tinh diem RICE, sau do doi chieu bang 2x2 Value-Effort de quyet dinh lam Now / Next / Later.

## RICE Scoring Rule

| Thanh phan | Cach cham |
| --- | --- |
| Reach | So nguoi / don vi bi tac dong trong 1 quy |
| Impact | 3 = rat cao, 2 = cao, 1 = trung binh, 0.5 = thap |
| Confidence | Muc do tu tin vao du lieu va gia dinh, tinh theo % |
| Effort | So person-month can de hoan thanh |
| RICE Score | Reach x Impact x Confidence / Effort |

## RICE Matrix - 5 Initiatives

| # | Initiative | Reach / quy | Impact | Confidence | Effort | RICE Score | Ly do |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | Import danh sach ruong, nong dan va lich mua vu tu Excel | 40 HTX | 3 | 85% | 1.5 | 68.0 | Giam nhap lieu thu cong, la nen tang cho tat ca tinh nang du bao va don hang. |
| 2 | Dashboard du bao san luong theo vung va thoi diem thu hoach | 25 HTX | 3 | 75% | 2.0 | 28.1 | Tao gia tri ro cho quan ly thu mua, giup nha may chuan bi kho va hop dong som hon. |
| 3 | Module tao va theo doi don thu mua tu nha may | 18 nha may / HTX | 2 | 70% | 1.5 | 16.8 | Bien du lieu mua vu thanh giao dich, nhung can quy trinh xac nhan va gia phu hop. |
| 4 | Canh bao cham cap nhat du lieu mua vu qua Zalo / email | 60 can bo / dau moi | 1 | 80% | 1.0 | 48.0 | Nhe ve ky thuat, tac dong lon den chat luong du lieu va tan suat su dung san pham. |
| 5 | Bao cao tai chinh lo hang: gia mua, chi phi, loi nhuan gop | 12 nha may | 2 | 60% | 2.5 | 5.8 | Gia tri cao nhung du lieu chi phi phuc tap, nen dua sau khi luong don hang on dinh. |

## Priority Ranking

| Rank | Initiative | RICE Score | Decision |
| ---: | --- | ---: | --- |
| 1 | Import danh sach ruong, nong dan va lich mua vu tu Excel | 68.0 | Now |
| 2 | Canh bao cham cap nhat du lieu mua vu qua Zalo / email | 48.0 | Now |
| 3 | Dashboard du bao san luong theo vung va thoi diem thu hoach | 28.1 | Next |
| 4 | Module tao va theo doi don thu mua tu nha may | 16.8 | Next |
| 5 | Bao cao tai chinh lo hang: gia mua, chi phi, loi nhuan gop | 5.8 | Later |

## 2x2 Value-Effort Matrix

### High Value - Low Effort: Do Now

| Initiative | Value | Effort | Giai thich |
| --- | --- | --- | --- |
| Import danh sach ruong, nong dan va lich mua vu tu Excel | High | Low | Mo khoa du lieu goc cho MVP, tiet kiem ngay thoi gian van hanh. |
| Canh bao cham cap nhat du lieu mua vu qua Zalo / email | High | Low | Cai thien chat luong du lieu voi effort nho, phu hop sprint dau. |

### High Value - High Effort: Plan Next

| Initiative | Value | Effort | Giai thich |
| --- | --- | --- | --- |
| Dashboard du bao san luong theo vung va thoi diem thu hoach | High | High | Can logic tong hop va kiem tra du lieu, nhung la loi ich chinh cua san pham. |
| Module tao va theo doi don thu mua tu nha may | High | Medium | Can quy trinh giao dich, trang thai don hang va xac nhan hai ben. |

### Low Value - Low Effort: Optional

| Initiative | Value | Effort | Giai thich |
| --- | --- | --- | --- |
| Mau email bao cao tu dong hang tuan | Medium | Low | Co ich cho adoption nhung chua phai gia tri cot loi. |

### Low Value - High Effort: Avoid / Later

| Initiative | Value | Effort | Giai thich |
| --- | --- | --- | --- |
| Bao cao tai chinh lo hang: gia mua, chi phi, loi nhuan gop | Medium | High | Can du lieu chi phi day du va chuan hoa ke toan, nen de sau MVP. |

## Final Priority Decision

**Now**

1. Import danh sach ruong, nong dan va lich mua vu tu Excel.
2. Canh bao cham cap nhat du lieu mua vu qua Zalo / email.

**Next**

1. Dashboard du bao san luong theo vung va thoi diem thu hoach.
2. Module tao va theo doi don thu mua tu nha may.

**Later**

1. Bao cao tai chinh lo hang: gia mua, chi phi, loi nhuan gop.
