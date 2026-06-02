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
| Информационных Технологий | https://zefs-cyber.github.io/analytics/dashboard.html?view=4&lock=1 |
| Финансово-Экономический | https://zefs-cyber.github.io/analytics/dashboard.html?view=10&lock=1 |
| По Закупкам и Логистике | https://zefs-cyber.github.io/analytics/dashboard.html?view=6&lock=1 |
| Человеческих Ресурсов | https://zefs-cyber.github.io/analytics/dashboard.html?view=8&lock=1 |
| Бухгалтерский и Юридический | https://zefs-cyber.github.io/analytics/dashboard.html?view=3&lock=1 |
| Административно-Хозяйственный | https://zefs-cyber.github.io/analytics/dashboard.html?view=0&lock=1 |
| Маркетинга и Развития | https://zefs-cyber.github.io/analytics/dashboard.html?view=5&lock=1 |
| Фармацевтической Промоции | https://zefs-cyber.github.io/analytics/dashboard.html?view=7&lock=1 |
| Дусти Фарма | https://zefs-cyber.github.io/analytics/dashboard.html?view=9&lock=1 |

Департамент задаётся только ссылкой (`?view=N`); в интерфейсе переключатель скрыт.

## ВНИМАНИЕ: безопасность
GitHub Pages — **публичный** хостинг. Данные встроены в файл, поэтому любой, у кого есть ссылка, увидит все задачи. `lock=1` только скрывает переключатель в интерфейсе и НЕ защищает данные. Если данные внутренние — используйте внутренний сервер (Nginx/IIS) с авторизацией.
