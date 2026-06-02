# Аналитика задач «Первая Форма»

Статический дашборд по задачам (данные встроены в `dashboard.html`). Серверная часть не нужна.

## Состав
- `index.html` — стартовая страница со ссылками по департаментам
- `dashboard.html` — интерактивный дашборд (фильтры, графики, тепловая карта)
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages

## Публикация на GitHub Pages
Репозиторий: https://github.com/zefs-cyber/analytics.git

Через командную строку:
```bash
git init
git add .
git commit -m "Add tasks analytics dashboard"
git branch -M main
git remote add origin https://github.com/zefs-cyber/analytics.git
git push -u origin main
```
Затем: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `/(root)` → Save.**

Через 1–2 минуты сайт будет доступен по адресу:
**https://zefs-cyber.github.io/analytics/**

## Ссылки по департаментам
- Стартовая: https://zefs-cyber.github.io/analytics/
- Полный дашборд: https://zefs-cyber.github.io/analytics/dashboard.html

| Департамент | Ссылка (для руководителя, lock=1) |
|---|---|
| Департамент Информационных Технологий | https://zefs-cyber.github.io/analytics/dashboard.html?view=4&lock=1 |
| Финансово Экономический Департамент | https://zefs-cyber.github.io/analytics/dashboard.html?view=10&lock=1 |
| Департамент по Закупкам и Логистике | https://zefs-cyber.github.io/analytics/dashboard.html?view=6&lock=1 |
| Департамент Человеческих Ресурсов | https://zefs-cyber.github.io/analytics/dashboard.html?view=8&lock=1 |
| Бухгалтерский и Юридический  Департамент | https://zefs-cyber.github.io/analytics/dashboard.html?view=3&lock=1 |
| Административно Хозяйственный Департамент | https://zefs-cyber.github.io/analytics/dashboard.html?view=0&lock=1 |
| Департамент Фармацевтической Промоции | https://zefs-cyber.github.io/analytics/dashboard.html?view=7&lock=1 |
