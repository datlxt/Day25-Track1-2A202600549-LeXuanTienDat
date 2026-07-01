# Day 25 - Dependency Map, Plan B and Critical Path

## Product

**RicePilot** - SaaS cho hop tac xa va nha may gao, tap trung vao du lieu mua vu, du bao san luong va quy trinh thu mua.

## Top 3 Dependencies

| # | Dependency | Owner | Why Critical | Current Status |
| ---: | --- | --- | --- | --- |
| 1 | Du lieu dau vao tu HTX: Excel danh sach ruong, nong dan, giong lua, dien tich, ngay gieo sa | HTX pilot + Product | Neu du lieu dau vao thieu hoac sai, import, dashboard va forecast deu khong dung | Chua chuan hoa |
| 2 | Kenh thong bao Zalo / email cho can bo HTX | Engineering + Operations | Can de nhac cap nhat du lieu dung han, tranh dashboard bi cu | Co email, Zalo can xac minh API / quy trinh |
| 3 | Quy trinh xac nhan don thu mua giua HTX va nha may | Product + Sales Ops | Anh huong den KR3 va kha nang chung minh gia tri kinh doanh | Can workshop voi 1-2 nha may |

## Dependency Map

```text
Excel data from HTX
  -> Import validation
  -> Clean season database
  -> Basic dashboard
  -> Forecast by area and harvest time
  -> Procurement planning
  -> Purchase order workflow

Notification channel
  -> Reminder rules
  -> On-time data updates
  -> Reliable dashboard
  -> Higher trust in forecast

Procurement process
  -> Order statuses
  -> Confirmation rules
  -> Order tracking
  -> Revenue / gross margin reports
```

## Plan B

| Dependency | Main Plan | Plan B | Trigger |
| --- | --- | --- | --- |
| HTX data not standardized | Dung Excel template chuan va import validator | Product team lam data cleaning ban dau cho 3 HTX dau tien, sau do tao rules tu loi lap lai | Import error rate > 20% trong Week 1 |
| Zalo integration delayed | Gui canh bao qua Zalo Official Account hoac API | Dung email + Google Sheet task list + manual reminder trong 2 tuan | Khong co Zalo approval truoc cuoi Week 1 |
| Procurement process unclear | Workshop voi nha may va HTX de chot trang thai don hang | Lam version toi gian: request, confirmed, completed; cac buoc khac ghi note thu cong | Qua Week 2 van chua chot quy trinh |

## Critical Path

| Step | Task | Depends On | Duration | Output |
| ---: | --- | --- | ---: | --- |
| 1 | Chot Excel template va truong du lieu bat buoc | HTX data sample | 2 days | Data template v1 |
| 2 | Xay import validator va man hinh upload | Step 1 | 4 days | Import flow |
| 3 | Import du lieu 5 HTX pilot | Step 2 | 3 days | Clean season database |
| 4 | Tao dashboard co ban theo HTX / vung / mua vu | Step 3 | 4 days | MVP dashboard |
| 5 | Cau hinh canh bao cham cap nhat | Step 3 | 3 days | Reminder rules |
| 6 | Thu thap feedback tu HTX va nha may | Step 4, Step 5 | 3 days | Backlog Next |
| 7 | Thiet ke workflow don thu mua toi gian | Step 6 | 4 days | Procurement spec |

## Critical Path Summary

**Critical path:** Data template -> Import validator -> Pilot data import -> Basic dashboard -> Reminder rules -> Feedback -> Procurement workflow.

Tong thoi gian toi thieu cho MVP Day25-ready: **23 ngay lam viec** neu khong co blocker lon.

## Blockers and Mitigation

| Blocker | Impact | Mitigation |
| --- | --- | --- |
| HTX gui file thieu truong bat buoc | Cham import, sai dashboard | Danh dau required fields, tra loi bang file loi co cot ly do |
| Du lieu ngay gieo sa / thu hoach khong nhat quan | Forecast sai | Chuan hoa date format, cho phep empty nhung danh dau confidence thap |
| Can bo khong doc email | Cap nhat cham | Dung song song Zalo / phone reminder trong pilot |
| Nha may yeu cau nhieu trang thai don hang | Scope tang | Khoa MVP vao 3 trang thai toi thieu va dua yeu cau khac vao Later |

## RACI

| Work item | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Excel template | Product | Product Lead | HTX pilot | Engineering |
| Import flow | Engineering | Tech Lead | Product | HTX pilot |
| Dashboard | Engineering | Product Lead | HTX + nha may | Sales Ops |
| Reminder rules | Engineering | Ops Lead | HTX pilot | Product |
| Procurement workflow | Product | Product Lead | Nha may + HTX | Engineering |

