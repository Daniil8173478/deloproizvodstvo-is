# Подключение локального репозитория к GitHub

Вместо `<URL>` используется HTTPS-адрес публичного репозитория.

```powershell
git init -b main
git config user.name "Daniil Kolkov"
git config user.email "<GitHub noreply address>"
git add -A
git commit -m "Создана основа проекта"
git remote add origin <URL>
git push -u origin main
```

Клонирование в другую папку:

```powershell
git clone <URL> deloproizvodstvo-copy
```

Получение сведений об удалённых ветках без слияния:

```powershell
git fetch origin
git branch -a
```

Получение и интеграция изменений текущей ветки:

```powershell
git pull
```

Команды `fetch` и `pull` применяются в разных ситуациях: первая обновляет сведения об удалённом репозитории, вторая получает изменения и интегрирует их в текущую локальную ветку.
