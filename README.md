# Поворотный портрет

Одностраничный сайт: 3D-голова, 10 положений, звук на каждую смену. Звук — .ogg.

## Озвучка
Положи в папку `sounds/` под ЭТИМИ именами (сейчас там тихие заглушки — перезапиши):

| Что говоришь | Имя файла             |
|--------------|-----------------------|
| «прямо»      | sounds/pryamo.ogg     |
| «полу лево»  | sounds/polulevo.ogg   |
| «лево»       | sounds/levo.ogg       |
| «полу право» | sounds/polupravo.ogg  |
| «право»      | sounds/pravo.ogg      |
| «вверх»      | sounds/vverh.ogg      |
| «вниз»       | sounds/vniz.ogg       |

Имена — латиницей и строго в нижнем регистре (GitHub Pages чувствителен к регистру).

## Публикация на GitHub Pages
```
git init
git add .
git commit -m "Поворотный портрет"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```
Затем: Settings → Pages → Source: Deploy from a branch → main → /(root) → Save.
Сайт: https://USERNAME.github.io/REPO/
