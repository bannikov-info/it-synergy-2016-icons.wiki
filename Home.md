#Workflow создания иконок.

Чтобы у нас получились однородные иконки, предлагаю всем использовать описанный ниже процесс.

В качестве заготовок я использовал [набор иконок интерфейса Material](https://design.google.com/icons/) от Google. Получить их можно клонировав [репозиторий проекта на GitHub](https://github.com/google/material-design-icons/) или скачать целиком в виде [ZIP-архива](https://github.com/google/material-design-icons/archive/master.zip). Хотя там можно найти далеко не все что вам может потребоваться, и возможно вы или ваши специалисты бализаж нарисуете еще лучше, так что не зацикливайтесь только на этом наборе. К тому же можно с легкостью нагк=углить еще много всяких SVG-иконок.

Для рисования нужно использовать любой векторный редактор, умеющий работать с файлами в формате SVG. В частности я использовал бесплатный  open source редактор Inkscape. Он прост в освоении и для нашей задачи достаточно изучить вводный обучающий курс (не более 2 часов), который доступен через его меню Справка > Учебник > Inkscape Основы. Скачать редактор можно со [страницы загрузки](https://inkscape.org/ru/download/) сайта проекта. Есть установочники как для Windows так и для Linux, MacOS.

1. Иконки должны быть размера 48х48px. (Файл > Свойства документа).<br/> ![](https://raw.githubusercontent.com/bannikov-info/it-synergy-2016-icons/master/wiki/img/home/img1.png)
2. Формат файла – SVG. Можете сохранить все свои иконки в одном файле, но тогда каждая из них должна быть сгруппирована в отдельную группу.
3. У иконки должна быть квадратная рамка толщиной 4px с закругленными внешними углами радиусом 2px и прямыми внутренними <br/> ![](https://raw.githubusercontent.com/bannikov-info/it-synergy-2016-icons/master/wiki/img/home/img2.png) ![](https://github.com/bannikov-info/it-synergy-2016-icons/raw/master/wiki/img/home/icons1.png)
4. Определяемся с внешним видом иконки для всей группы. Рисуем её и размещаем в центре рамки. <br/> ![](https://github.com/bannikov-info/it-synergy-2016-icons/raw/master/wiki/img/home/icons2.png)
5. Для иконок сущностей группы разрабатываем шаблон путём уменьшения размера иконки <br/> ![](https://github.com/bannikov-info/it-synergy-2016-icons/raw/master/wiki/img/home/icons3.png)
6. Для каждой сущности группы разрабатывается иконка и помещается в центр шаблона. <br/> ![](https://github.com/bannikov-info/it-synergy-2016-icons/raw/master/wiki/img/home/icons4.png)
7. Выбираем 2 контрастных по отношению друг к другу цвета: основной и акцентный.
8. Основным цветом окрашиваются иконка сущности и рамка, акцентным цветом окрашивается иконка группы, которая находится в углу рамки. <br/>[](https://github.com/bannikov-info/it-synergy-2016-icons/raw/master/wiki/img/home/icons5.png)

Как выбрать основной и акцентные цвета можно почитать в [гайдлайне Google по дизайну Material](https://www.google.com/design/spec/style/color.html#color-color-schemes).

[Вот ссылка](https://raw.githubusercontent.com/bannikov-info/it-synergy-2016-icons/master/assets/google-material.gpl) на мой файл палитры цветов Material. Закиньте его в паку \Program Files\Inkscape\share\palettes\, перезапустите Inkscape, откройте диалог образцов цветов (Вид > Образцы цветов)  и в списке доступных палитр должна появиться палитра Google Material. Палитра цветов для Иллюстратора и Корела есть в [гайдлайне выше](https://www.google.com/design/spec/style/color.html#color-color-schemes).

В итоге для группы “Способы коммуникации” у меня получилось нечто такое <br/> ![](https://cdn.rawgit.com/bannikov-info/it-synergy-2016-icons/master/communication-icons/icons.svg). 