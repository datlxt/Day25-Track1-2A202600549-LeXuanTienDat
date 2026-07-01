# Day 25 - OKRs

## Product

**RicePilot** - nen tang quan ly du lieu mua vu va dieu phoi thu mua cho hop tac xa gao va nha may.

## Objective

**Ra mat MVP RicePilot giup 5 hop tac xa pilot so hoa du lieu mua vu, cap nhat du lieu deu dan va tao co so cho quy trinh thu mua minh bach trong 1 quy.**

## Key Results

| KR | Metric | Target | Why it matters |
| --- | --- | ---: | --- |
| KR1 | So HTX pilot co du lieu ruong, nong dan va lich mua vu duoc import thanh cong | 5 HTX | Neu khong co du lieu goc, cac tinh nang forecast va thu mua khong co gia tri. |
| KR2 | Ty le ban ghi mua vu duoc cap nhat dung han moi tuan | >= 75% | Du lieu cap nhat deu giup dashboard va du bao dang tin cay hon. |
| KR3 | So don thu mua / yeu cau thu mua duoc ghi nhan tren he thong | >= 30 don | Chung minh san pham khong chi la dashboard ma co tac dong den workflow kinh doanh. |

## Initiative Mapping

| Initiative | Supports KR | Priority | Owner |
| --- | --- | --- | --- |
| Import danh sach ruong, nong dan va lich mua vu tu Excel | KR1 | P0 | Product + Engineering |
| Canh bao cham cap nhat du lieu qua Zalo / email | KR2 | P0 | Engineering |
| Dashboard du bao san luong theo vung va thoi diem thu hoach | KR2 | P1 | Product + Data |
| Module tao va theo doi don thu mua | KR3 | P1 | Product + Engineering |
| Bao cao tai chinh lo hang | KR3 | P2 | Finance Ops |

## Weekly Check-in Template

| Week | KR1: HTX imported | KR2: On-time update rate | KR3: Procurement orders | Notes |
| --- | ---: | ---: | ---: | --- |
| Week 1 | 1 / 5 | 40% | 0 | Hoan thanh template import va pilot HTX dau tien. |
| Week 2 | 3 / 5 | 60% | 5 | Bat dau canh bao du lieu cham. |
| Week 3 | 5 / 5 | 70% | 15 | Dashboard co ban duoc dung trong hop van hanh. |
| Week 4 | 5 / 5 | 75% | 30 | Dat muc tieu MVP, chuan bi phase Next. |

## Health Metrics

| Metric | Good | Watch | Bad |
| --- | --- | --- | --- |
| Weekly active HTX | >= 5 | 3-4 | <= 2 |
| Import error rate | <= 10% | 10-20% | > 20% |
| Missing field rate | <= 5% | 5-15% | > 15% |
| Order completion rate | >= 60% | 30-59% | < 30% |

## Assumptions

1. Moi HTX co it nhat mot file Excel hien tai ve nong dan, dien tich va lich mua vu.
2. Can bo HTX san sang cap nhat du lieu hang tuan neu co template don gian.
3. Nha may co nhu cau xem san luong sap thu hoach truoc khi dat don.

## Out of Scope for This Objective

| Item | Reason |
| --- | --- |
| Thanh toan truc tuyen | Chua can cho pilot, phap ly va doi soat phuc tap. |
| Hop dong dien tu day du | Can quy trinh phap ly rieng, nen lam sau khi co don thu mua that. |
| AI forecast nang cao | MVP chi can forecast rule-based de kiem chung gia tri. |

