# Can Tho Tourism Portal — Front-end

Front-end templates for a tourism portal of Can Tho city, Vietnam: destinations, food, accommodation, travel agencies, services, maps, 360° views, news and visitor surveys.

**Live:** https://deocomate.github.io/webcanthodev.github.io/pages/trang-chu.html

## Pages

| Area | Pages (`pages/`) |
|---|---|
| Home and introduction | `trang-chu`, `den-voi-can-tho` |
| Destinations | `diem-den`, `lich-trinh-27`, `camera-360`, `list-anh` |
| Food, stays, services | `am-thuc`, `co-so-luu-tru`, `dich-vu-mua-sam`, `dich-vu-giai-tri`, `y-te`, `tien-ich`, `lu-hanh` |
| Maps | `ban-do`, `ban-do-2`, `ban-do-chi-tiet` |
| News and surveys | `tin-tuc`, `khao-sat`, `danh-sach-khao-sat`, `phan-hoi` |
| Account (`pages-thaianh/`) | login, registration, profile, booking, itinerary details |

Most listing pages have a matching `-chi-tiet` (detail) page.

## Tech

HTML, SCSS compiled with node-sass, Bootstrap 5, jQuery, Slick carousel, Select2.

```bash
npm install
npm run watch:scss   # compile scss/main.scss to assets/css/main.css
```
