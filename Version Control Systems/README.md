# Домашнее задание к занятию «Системы контроля версий» — Илембетов Василь Ражапович

[English version](README_EN.md)

> Результат работы — отдельный репозиторий курса: **https://github.com/Ilembet/devops-netology**
> Здесь описан ход выполнения, скриншоты — из рабочего терминала Git Bash.

Задание выполнено в **Git Bash на Windows**. Цель — подготовить репозиторий к работе и отработать сохранение, перемещение и удаление файлов в системе контроля версий.

---

## Задание 1. Создание и настройка репозитория

### Репозиторий и первый коммит

На GitHub создан публичный репозиторий `devops-netology` с галочкой **Add a README file**, затем склонирован по HTTPS и настроен Git:

```bash
git clone https://github.com/Ilembet/devops-netology.git
cd devops-netology
git config --global user.name "Имя Фамилия"
git config --global user.email "email@example.com"
git status
```

![Создание репозитория на GitHub](img/01-create-repo.png)

![Клонирование и настройка Git](img/02-clone-config.png)

Далее отработаны состояния файла на примере `README.md`:

```bash
# правим README.md → состояние Modified
git status            # README.md изменён (не в индексе)
git diff              # показывает незастейдженные изменения
git diff --staged     # пусто — в индексе ничего нет

git add README.md     # README.md → состояние Staged
git diff              # теперь пусто
git diff --staged     # показывает застейдженные изменения

git commit -m "First commit"
git status            # working tree clean
```

![Состояния файла: Modified → Staged](img/03-first-commit-states.png)

![Первый коммит](img/04-first-commit.png)

Ключевой вывод: `git diff` сравнивает **рабочий каталог с индексом**, а `git diff --staged` — **индекс с последним коммитом**.

### Файлы .gitignore и второй коммит

Создан корневой `.gitignore`, затем каталог `terraform` с `.gitignore` по стандартному примеру GitHub. В `README.md` своими словами описано, что будет игнорироваться.

Корневой `.gitignore`:
```gitignore
.DS_Store
Thumbs.db
.idea/
.vscode/
*.swp
*.log
```

`terraform/.gitignore` (из github/gitignore/Terraform.gitignore) — разбор масок по синтаксису gitignore:

- `**/.terraform/*` — всё содержимое любого каталога с именем `.terraform` на любом уровне вложенности;
- `*.tfstate` — все файлы, имя которых заканчивается на `.tfstate`;
- `*.tfstate.*` — все файлы, в имени которых есть `.tfstate.` с любым текстом после;
- `crash.log` — файл ровно с именем `crash.log` (точное совпадение);
- `*.tfvars` — все файлы, имя которых заканчивается на `.tfvars`;
- `override.tf` — файл ровно с именем `override.tf` (точное совпадение).

```bash
git add .
git commit -m "Added gitignore"
```

![Добавление .gitignore и второй коммит](img/05-gitignore.png)

---

## Задание 2. Эксперимент с удалением и перемещением файлов

### Временные файлы (третий коммит)

```bash
echo "will_be_deleted" > will_be_deleted.txt
echo "will_be_moved"  > will_be_moved.txt
git add will_be_deleted.txt will_be_moved.txt
git commit -m "Prepare to delete and move"
```

### Удаление и перемещение (четвёртый коммит)

Удаление и переименование выполнены средствами Git, чтобы изменения сразу попали и на диск, и в индекс:

```bash
git rm will_be_deleted.txt
git mv will_be_moved.txt has_been_moved.txt
git status            # deleted: will_be_deleted.txt; renamed: will_be_moved → has_been_moved
git commit -m "Moved and deleted"
```

---

## Проверка и отправка

```bash
git log --oneline
git push
```

В истории пять коммитов:

```
Moved and deleted
Prepare to delete and move
Added gitignore
First commit
Initial commit        ← создан GitHub при инициализации репозитория
```

![Удаление и перемещение файлов, итоговый git log и push](img/06-delete-move-log.png)

**Итог:** репозиторий подготовлен к работе, отработаны все четыре операции — создание, изменение, удаление и перемещение файлов под контролем версий. Готовый репозиторий: **https://github.com/Ilembet/devops-netology**.
