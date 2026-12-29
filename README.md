# Дай іксу спокій (Leave x Alone)

**English** · [Українська](#українська)

A browser game about solving equations. It shows why a number changes its sign when it moves across the equals
sign, and why a factor turns into a divisor. One HTML file, for a computer or a phone. The game is in Ukrainian.

**▶ [Play](https://ninjapanas.github.io/dai-iksu-spokiy/)**

![On the bridge between two floating islands the number −56 turns over and becomes +56](docs/preview.png)

## The idea

x is an introvert and wants to be alone on its island. The equals sign is a bridge to the other island, and the
player drags the numbers across it.

- On the bridge a number turns over right under the finger: −56 becomes +56, "times 3" becomes "divided by 3".
- Something always stays in the old place: 0 after a term, 1 after a factor.
- While only one side has changed, the islands are tilted and the equals sign is crossed out.
- The button **Чому так можна?** ("Why is this allowed?") replays the move as what it really is: the same
  operation on both sides.

## What is inside

- **Урок** (Lesson): a title screen and eight short slides, some of them with numbers to drag.
- **Гра** (Game): 27 levels, from `x + 5 = 12` to brackets and formulas such as `S = v·t` and `I = U/R`.
- **Своє рівняння** (Your own equation): type an example from a textbook, or a formula and the letter to find,
  or take a random equation. Equations with powers are not supported.

Every move is also written down at the bottom of the screen, the way it is done on paper.

## For teachers

By default the numbers turn over by themselves, so a level can be passed without thinking. In the game, tick
**Сам обираю, що станеться на мосту** ("I choose what happens on the bridge"): now the student picks the operation,
for example `: 3`, `· 3` or `−3`, and a mistake gets an explanation.

There are no accounts. The stars for the levels are kept in the browser.

## Offline

Download `index.html` and open it in a browser. Without internet the game works the same, only the fonts are simpler.

## Author and licence

Copyright © 2026 Viktor Zhukov ([NinjaPanas](https://github.com/NinjaPanas)).
Written together with Claude (Anthropic).

Licensed under the [GNU GPL version 3](LICENSE) or later: you may use, change and share the game freely,
but changed versions must stay open under the same licence.

---

## Українська

Гра в браузері про розв'язування рівнянь. Вона показує, чому число міняє знак, коли переходить через знак рівності,
і чому множник стає дільником. Один файл HTML, для комп'ютера й телефона.

**▶ [Грати](https://ninjapanas.github.io/dai-iksu-spokiy/)**

### Задум

Ікс інтроверт і хоче лишитися сам на своєму острові. Знак рівності тут міст до сусіднього острова, і гравець
перетягує числа через нього.

- На мосту число перевертається просто під пальцем: −56 стає +56, множення на 3 стає діленням на 3.
- На старому місці завжди щось лишається: 0 після доданка, 1 після множника.
- Поки змінився лише один бік, острови перекошені, а знак рівності перекреслений.
- Кнопка **Чому так можна?** показує той самий хід по-справжньому: як однакову дію з обома боками.

### Що всередині

- **Урок**: заставка й вісім коротких слайдів, на деяких уже можна тягати числа.
- **Гра**: 27 рівнів, від `x + 5 = 12` до дужок і формул на зразок `S = v·t` та `I = U/R`.
- **Своє рівняння**: впиши приклад із підручника або формулу й літеру, яку треба знайти, чи візьми випадкове рівняння.
  Рівняння зі степенями не підтримуються.

Кожен хід одразу записується внизу екрана так, як його пишуть у зошиті.

### Для вчителів

Спочатку числа перевертаються самі, тож рівень можна пройти, не замислюючись. Постав у грі галочку
**Сам обираю, що станеться на мосту**: тепер учень сам вибирає дію, наприклад `: 3`, `· 3` чи `−3`,
а після помилки бачить пояснення.

Реєстрації немає. Зірки за рівні зберігаються в браузері.

### Без інтернету

Завантаж `index.html` і відкрий його в браузері. Без інтернету гра працює так само, тільки шрифти простіші.

### Автор і ліцензія

Copyright © 2026 Viktor Zhukov ([NinjaPanas](https://github.com/NinjaPanas)).
Гру написано разом із Claude (Anthropic).

Ліцензія: [GNU GPL версії 3](LICENSE) або новішої. Грою можна вільно користуватися, змінювати й поширювати її,
але змінені версії теж мають бути відкритими під цією ліцензією.
