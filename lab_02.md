# 1. Задание 1

- 1.Создайте локальный репозиторий

![image](uploads/8820f2c83043d9fdc5437c6ba6b80023/image.png)

Для создания локального репозитория воспользуемся командой “git init”

![image](uploads/4f6ab508cb123e6ac2b586890dddef3f/image.png)

- 2.Создайте файл .gitignore

![image](uploads/a288cfdc2b063a4f3e62591faf1de28b/image.png)

- 3.Скопируйте в рабочую директорию файлы лабораторной работы в соответствии

![image](uploads/8e82da6bda6ee8620decbf9180b3d908/image.png)

- 4.Создайте отдельную ветвь для исправления ошибки

![image](uploads/1f876f7d30406ad5c02c552f9af48b6e/image.png)

- 5.Изучите исходный код программы, помещенной под версионный контроль. Добавьте
комментарии, описывающие назначение функций программы. Поместите изменения под
версионный контроль.

![image](uploads/830a3dece26c86615e3b59ae1129e1ea/image.png)

![image](uploads/e06489667ed2cb53d3988ad9dede6975/image.png)

![image](uploads/f093a50a6129679e4d5b75b7ddfbf971/image.png)

6. Добавьте тест, демонстрирующий наличие ошибки в программе. Поместите изменения
под версионный контроль
![image](uploads/e6dfd7daad976ba118449510fe878858/image.png)

ошибка результата

![image](uploads/53fd64402f0e8539644a4929b3defda9/image.png)

![image](uploads/e9307581804ee37842b71a1f1a3e780a/image.png)

- 7.Создайте issue и опишите ошибку. В ошибке укажите «номер» ревизии, в которой был
добавлен тест, демонстрирующий наличие ошибки

issue:

https://git.iu7.bmstu.ru/iu7-cprog/iu7-cprog-labs-2021/iu7-cprog-labs-2021-vuminhquang/-/issues/2

![image](uploads/accdc2ecda2ed8eecd0ed6223b424d70/image.png)

- 8.Исправьте ошибку. Зафиксируйте изменения (укажите номер issue в комментарии к
фиксации).

![image](uploads/b83f64920f7a98096eef0da8baa3bfd8/image.png)

![image](uploads/148ed8bd3af517a277c8d7ef8bf1fbe7/image.png)

- 9.Опишите в issue суть сделанных изменений. Укажите «номер» ревизии, в которой ошибка была исправлена.

https://git.iu7.bmstu.ru/iu7-cprog/iu7-cprog-labs-2021/iu7-cprog-labs-2021-vuminhquang/-/issues/2

![image](uploads/2d58900ef92ffdf2027632d6f1f85b8b/image.png)

![image](uploads/205b32734fc8e6cfe7e7dfd7cee12950/image.png)

- 10.Переключитесь на ветку master и выполните объединение изменений 

 Не произошел конфликт при объединении изменений

![image](uploads/c88e27aa1de59a6e3605bb0bc9fa8762/image.png)

- 11. Укажите в issue «номер» ревизии, в которой исправления были перенесены из ветки fix в
ветвь mаster. Закройте issue.

![image](uploads/2c0374056ff78ae9440082c25cc12669/image.png)

- 12. Проанализируйте историю изменений в вашем репозитории с помощью команды "git log
--oneline --graph --all". Проанализировав изменения, объясните почему не было конфликта
при объединении изменений.

![image](uploads/7399e99ce99679719e9b354b0fa09c9a/image.png)

# 2. Задание 2

Исходными данным для выполнений данного задания является репозиторий.

- 1.Распакуйте репозиторий.

![image](uploads/4bf9486e4316fd6dafdcc1b7269d42e0/image.png)

![image](uploads/6fad5ae73d2c32833c397739799488c4/image.png)

- 2.Проанализируйте историю изменений в этом репозитории

Проанализируйте историю изменений в этом репозитории.Для начала посмотрим сколько ветвей в нем.В репозитории 2 ветви: master и develop.

![image](uploads/72f0765a8a7c1a4234df91f8a0aa296b/image.png)

Посмотрим сколько пользователей работали в репозитории

![image](uploads/996a0466cbfe680ab82c39cb861fb7b7/image.png)

На ветке master работал один пользователь с ником Minstrel.Перейдем на ветку develop

![image](uploads/c2b0ee9d52fe324d92df8054cbea4d0c/image.png)

![image](uploads/620da70e2cc9429ff1f0cb5697c31373/image.png)

![image](uploads/8662764e7c81fe2eca242984346a928f/image.png)

В репозитории находится 11 элементов.
Первым внес изменения Minstrel на двух ветках.Затем Songster внес изменения на ветке develop.Minstrel внес изменение на ветке master,Songster внес изменения на ветке develop.

**Переносим изменения из ветви develop в master**.Происходит конфликт.

![image](uploads/8c819793e37af3b24dcb6c13546cff59/image.png)

![image](uploads/b0fd49bfd976bfde237e657a11d7a52d/image.png)

![image](uploads/2b26e16cbc4e8e64776c540a3969aff8/image.png)

Проверим статус

![image](uploads/42c9f9a9f530c78d406b2b7fd1292bff/image.png)

Внесем правки в файл song.txt.Добавим его под версионный контроль и зафиксируем изменение.

![image](uploads/2037d99d3f409d8fff05f2ee6e93db8b/image.png)

Проанализируем изменения

![image](uploads/392a81a4acefe52c958cf2bf771f549a/image.png)

Повторим слияние

![image](uploads/cca191aff9d14b9f667c0d550f5a43e4/image.png)

# 3. Задание 3.
**Задание 3.1**

[merge request](https://git.iu7.bmstu.ru/iu7-cprog/iu7-cprog-labs-2021/iu7-cprog-labs-2021-vuminhquang/-/merge_requests/11)

**Задание 3.2**

![image](uploads/0155b82b50d80bec35568d02b9349877/image.png)

![image](uploads/a7ae25f430f3dd139f69580425ab47ff/image.png)

Переходим на ветку lab_02_a

![image](uploads/d0b8cc9040a5815c716487b5f657d638/image.png)

Создаем файлы lab_02_a.txt и .gitignore,добавляем их под версионный контроль

![image](uploads/0d5873004b01f96e86d96ece03dea072/image.png)

Фиксируем изменения

![image](uploads/b1c52efc7ba230cee82db00785b9e352/image.png)

Отправляем изменения в удаленный репозиторий и создаём merge request

![image](uploads/0aa94c0ba80de47967c6338fd28441bd/image.png)

Переходим на ветку lab_02_b

![image](uploads/1b013cfef5c6e0a2c1cb3b5267bf1e65/image.png)

Создаем файлы lab_02_b.txt и .gitignore,добавляем их под версионный контроль

![image](uploads/9ddd67b660a766df439534fb00fe76d8/image.png)

Фиксируем изменения

![image](uploads/b603ee33298f9618ca3827653724c7ec/image.png))

Отправляем изменения в удаленный репозиторий и создаём merge request

![image](uploads/3fadfd0fd15565964cea13fd55c13020/image.png)

![image](uploads/e2b8a9fa4e7fb199634b01ecdfbedc3d/image.png)

![image](uploads/91de5d2579a438da6b9a6d37d7dd393c/image.png)

![image](uploads/77f24750fd8e214d9354cef1c6744b5a/image.png)

![image](uploads/58233075c31f4557ff2102b721ae2f03/image.png)

Разрешаем конфликт и фиксируем изменения.Отправим изменения в удаленный репозиторий.

![image](uploads/784000218f3e48fa01e32820bc0b0196/image.png)

**Задание 3.3**
Получаем копию удаленного репозитория 

![image](uploads/49b53624f21085a8c503ee20e266f98b/image.png)

На основе ветки master создаем ветку lab_02_c и переключаемся на неё.

![image](uploads/c391d338bcd2a6c76d2a85a9a3ee7c63/image.png)

Добавляем под версионный контроль текстовый файл lab_02_c и фиксируем изенения

![image](uploads/5156f3e4b1dbadc5c46cd07d20b325e6/image.png)

Отправляем изменения в удалённый репозиторий

![image](uploads/e5d91e949a9447e1a5b0f3352c271e0c/image.png)

Добавляем в текстовый файл 3 абзац и фиксируем изменения в локальном репозитории, но не отправляем эти изменения в удаленный репозиторий

![image](uploads/e1226af9ddefab81a888fb89c3a00e25/image.png)

Клонируем удаленный репозиторий в другую директорию

![image](uploads/fa6d3b6b30b2f649895f274cb7ab9a7b/image.png)

Переключаемся на ветку lab_02_c

![image](uploads/44ab350cd06e23e06fcfda58aeec102f/image.png)

Добавляем в текстовый файл абзац #2, выполняем фиксацию, после чего отправляем изменения в удаленный репозиторий.

![image](uploads/03e761a80030b285e678474a152087c3/image.png)

![image](uploads/4bd869a8803906a3055a0f2aba4316c7/image.png)

Переходим в первую копию удаленного репозитория.Пытаемся отправить изменения. Произошла ошибка, потому что уже были внесены изменения в удалённом репозитории.

Устраняем конфликт. Фиксируем изменения и отправляем их в удалённый репозиторий.
Не удалось провести автоматическое слияние; исправьте конфликты и сделайте коммит результата.

![image](uploads/8690f55cacaaa8d0efed78d64807bee8/image.png)

![image](uploads/3c86882cfcb132048f486cd5098ffa74/image.png)