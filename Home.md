Welcome to the rdf-scheme-editor wiki!

# Лаб №1 Основы IDE
1. Установить VS Code и плагины
1. Изучить работу с JS кодом в среде VS Code

# Лаб №2 Разработать компонент React.JS
1. Установить Nodejs (в систему, или использовать docker контейнер)
2. Склонировать (или спулить) репозиторий https://github.com/agentlab/rdf-scheme-editor.git
3. Скачать зависимости с помощью npm install
4. Запустить сторибук с помощью npm run storybook
5. Изучить стори Hello.stories.js [Руководство по сторибук с шага Step 4](https://storybook.js.org/docs/guides/guide-react/)
6. Написать свою стори с меню (блок меню слева) [RDF4J](https://agentlab.ru/rdf4j-workbench/) с использованием [Ant Design Menu](https://ant.design/components/menu/)
7. Показать стори преподавателю и обсудить
8. Получить задание на защиту (самостоятельно сделать компонент React.JS в сторибук)

# Лаб №3
1. Склонировать (или спулить) и открыть в VS Code репозиторий https://github.com/agentlab/rdf-scheme-editor.git
2. Прочитать руководство, сделать минимальный пример [Create react apps: Running Tests](https://facebook.github.io/create-react-app/docs/running-tests)
3. Сделать юнит-тест функции executeGet, воспользовавшись кодом из Repositories.stories.js

* Обратите внимание, что код в Repositories.stories.js асинхронный и для него надо использовать советы из [Jest: Testing Asynchronous Code](https://jestjs.io/docs/en/asynchronous)

Более подробное руководство по Jest вообще и матчерам в частности:

* [Jest: Getting started](https://jestjs.io/docs/en/getting-started.html)
* [Jest: Using matchers](https://jestjs.io/docs/en/using-matchers)