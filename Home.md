Задания на лабораторные работы по курсу Разработка ПО для JS & React

# 1. Основы IDE
1. Установить VS Code и плагины
1. Изучить работу с JS кодом в среде VS Code

# 2. Разработать простейший компонент React.JS
1. Установить Nodejs (в систему, или использовать docker контейнер)
1. Склонировать (или спулить) репозиторий https://github.com/agentlab/rdf-scheme-editor.git
1. Скачать зависимости с помощью npm install
1. Запустить сторибук с помощью npm run storybook
1. Изучить стори Hello.stories.js [Руководство по сторибук с шага Step 4](https://storybook.js.org/docs/guides/guide-react/)
1. Написать свою стори с меню (блок меню слева) [RDF4J](https://agentlab.ru/rdf4j-workbench/) с использованием [Ant Design Menu](https://ant.design/components/menu/)
1. Показать стори преподавателю и обсудить
1. Получить задание на защиту (самостоятельно сделать компонент React.JS в сторибук)

# 3. Разработать Jest тест
1. Склонировать (или спулить) и открыть в VS Code репозиторий https://github.com/agentlab/rdf-scheme-editor.git
1. Прочитать руководство, сделать минимальный пример [Create react apps: Running Tests](https://facebook.github.io/create-react-app/docs/running-tests)
1. Сделать юнит-тест функции executeGet, воспользовавшись кодом из Repositories.stories.js

Обратите внимание, что код в Repositories.stories.js асинхронный и для него надо использовать советы из [Jest: Testing Asynchronous Code](https://jestjs.io/docs/en/asynchronous)

Более подробное руководство по Jest вообще и матчерам в частности:

* [Jest: Getting started](https://jestjs.io/docs/en/getting-started.html)
* [Jest: Using matchers](https://jestjs.io/docs/en/using-matchers)

# 4. Взаимодействие React компонентов. Хуки, состояния, контексты. Композиция React компонентов.
1. Изучить документацию на React Hooks API
   1. https://reactjs.org/docs/hooks-intro.html
   1. https://reactjs.org/docs/hooks-overview.html
1. Изучить пример Repositories.stories.js
1. Разработать получение данных с сервера agentlab.ru для компонента из components/ContextInRepository.stories.js
   1. пример того, как должна выглядеть форма https://agentlab.ru/rdf4j-workbench/repositories/reqs/contexts
   1. API сервера по получению списка контекстов http://docs.rdf4j.org/rest-api/#_context_list

# 5. Тестирование взаимодействующих React компонентов, производительность: профилирование и тесты
* https://jestjs.io/docs/en/tutorial-react
* https://reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html
* https://reactjs.org/docs/hooks-faq.html#performance-optimizations

# 6. Сборка React компонентов и библиотек, публикация на сервере

# 7. Динамическая модульность

# 8. Тестирование динамических модулей и системное тестирование