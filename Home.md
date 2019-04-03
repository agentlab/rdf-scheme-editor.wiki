Welcome to the rdf-scheme-editor wiki!

# Лабораторная работа №2

0 Установить Nodejs (в систему, или использовать docker контейнер)

1 Склонировать (или спулить) репозиторий https://github.com/agentlab/rdf-scheme-editor.git

2 Скачать зависимости с помощью npm install

3 Запустить сторибук с помощью npm run storybook

4 Изучить стори Hello.stories.js

[Руководство по сторибук с шага Step 4](https://storybook.js.org/docs/guides/guide-react/)

5 Написать свою стори с меню (блок меню слева) [RDF4J](https://agentlab.ru/rdf4j-workbench/) с использованием [Ant Design Menu](https://ant.design/components/menu/)

6 Показать стори преподавателю и обсудить

7 Получить задание на защиту (самостоятельно сделать компонент React.JS в сторибук)

# Лабораторная работа №3

1 Склонировать (или спулить) репозиторий https://github.com/agentlab/rdf-scheme-editor.git
* Открыть в VS Code

2 Прочитать руководство, сделать минимальный пример

[Create react apps: Running Tests](https://facebook.github.io/create-react-app/docs/running-tests)

3 Сделать юнит-тест функции executeGet, воспользовавшись кодом из Repositories.stories.js

* Обратите внимание, что код в Repositories.stories.js асинхронный и для него надо использовать советы из:

[Jest: Testing Asynchronous Code](https://jestjs.io/docs/en/asynchronous)

Более подробное руководство по Jest вообще и матчерам в частности:

* [Jest: Getting started](https://jestjs.io/docs/en/getting-started.html)
* [Jest: Using matchers](https://jestjs.io/docs/en/using-matchers)