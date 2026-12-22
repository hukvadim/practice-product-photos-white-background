# AGENTS.md — Зробити 15 фото товарів на білому фоні

Завдання DevGuide: https://devguide.com.ua/practice/product-photos-white-background · starter v1.0.0 · категорія: ai

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- exports: Усі 15 JPG квадратні й відповідають розмірам і вазі з README.
- white-frame: Тло біле, товар по центру з однаковим відступом.
- color-shape: Колір, форма й деталі свічок не змінені.
- edges: Краї не з’їдені, немає небажаних прозорих ділянок.
- comparison: Є сітка до/після та коротка інструкція.

Паспорт: `task.slug` = `product-photos-white-background`, `task.version` = `1.0.0`.
