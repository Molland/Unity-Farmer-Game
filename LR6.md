# Лабораторная работа №6: Мониторинг пайплайна, Webhooks и Telegram-оповещения

**ФИО:** Шмат А.Д.  
**Группа:** 23-СТ

---

## Шаг 1 — Создание Telegram-бота и получение параметров доступа

Бот создан через официального `@BotFather` командой `/newbot`: задано имя и username, оканчивающийся на `bot`. BotFather выдал токен вида `123456789:AAH…` — это пароль бота, поэтому в отчёт он не попадает.

Так как бот не может написать первым, с ним открыт личный чат и отправлена команда `/start`. После этого идентификатор чата получен запросом `getUpdates`:

```console
$ curl -s "https://api.telegram.org/bot<TOKEN>/getUpdates"
{"ok":true,"result":[{"update_id":...,"message":{"message_id":1,"from":{...},
 "chat":{"id":<CHAT_ID>,"first_name":"...","type":"private"},"date":...,"text":"/start",...}}]}
```

Из ответа взято поле `result[0].message.chat.id` — это и есть `TELEGRAM_CHAT_ID`.

---

## Шаг 2 — Добавление секретов в репозиторий

Токен и chat_id не хранятся в репозитории. Они добавлены в `Settings → Secrets and variables → Actions`:

| Имя секрета | Назначение |
|:--|:--|
| `TELEGRAM_BOT_TOKEN` | токен бота от `@BotFather` |
| `TELEGRAM_CHAT_ID` | идентификатор личного чата с ботом |

В файле `main.yml` и в коде проекта значения отсутствуют — используются только ссылки `${{ secrets.TELEGRAM_BOT_TOKEN }}` и `${{ secrets.TELEGRAM_CHAT_ID }}`. GitHub автоматически маскирует секреты в логах: шаг `Check secrets are configured` печатает переменные, но в журнале прогона вместо значений видны звёздочки (см. скриншот ниже).

### Скриншот — Секреты репозитория (значения скрыты)

![Settings → Secrets and variables → Actions](docs/lr6/github-secrets.png)

---

## Шаг 3 — Задача `notify` в пайплайне

В `.github/workflows/main.yml` добавлена седьмая задача. Итоговая цепочка зависимостей:

```text
sanity_check → run_tests → build_game → build_docker_image
                        ↘            ↘ deploy_to_pages
                         → mirror_repo
все задачи → notify (if: always())
```

Фрагмент задачи (ветки `elif` для остальных задач сокращены, полный текст — в файле):

```yaml
  # ЗАДАЧА 7 (ЛР №6): Telegram-оповещение о результате пайплайна
  # Реализует webhook вручную: по завершении всех задач отправляем POST-запрос
  # с JSON-нагрузкой в Telegram Bot API (без сторонних action-обёрток).
  notify:
    needs: [ sanity_check, run_tests, build_game, mirror_repo, build_docker_image, deploy_to_pages ]
    # always() — аналог after_script: задача выполняется при ЛЮБОМ исходе остальных,
    # в том числе если какая-то из них упала или была пропущена.
    # Дополнительно ограничиваем оригинальным репозиторием, чтобы не спамить
    # из зеркала-backup, где тяжёлые задачи пропускаются по условию.
    if: always() && github.repository == 'Molland/Unity-Farmer-Game'
    runs-on: ubuntu-latest
    steps:
      - name: Determine pipeline status
        id: status
        run: |
          echo "=== Статусы задач пайплайна ==="
          echo "sanity_check:       ${{ needs.sanity_check.result }}"
          echo "run_tests:          ${{ needs.run_tests.result }}"
          echo "build_game:         ${{ needs.build_game.result }}"
          echo "mirror_repo:        ${{ needs.mirror_repo.result }}"
          echo "build_docker_image: ${{ needs.build_docker_image.result }}"
          echo "deploy_to_pages:    ${{ needs.deploy_to_pages.result }}"

          # Первая задача, которая не завершилась успешно, становится "виновником"
          if [ "${{ needs.sanity_check.result }}" != "success" ]; then
            echo "stage=sanity_check" >> $GITHUB_OUTPUT
          elif [ "${{ needs.run_tests.result }}" != "success" ]; then
            echo "stage=run_tests" >> $GITHUB_OUTPUT
          ...
          else
            echo "stage=none" >> $GITHUB_OUTPUT
          fi
```

Полный текст задачи — в файле [`.github/workflows/main.yml`](.github/workflows/main.yml).

Ключевые решения:

1. **`needs` на все остальные задачи** — `notify` запускается последней и получает результаты каждой задачи через `needs.<имя>.result`. Без `needs` задача стартовала бы параллельно с остальными и не знала бы их статусов.
2. **`if: always()`** — аналог `after_script`: по умолчанию GitHub запускает задачу только при успехе зависимостей, то есть уведомление о падении не пришло бы никогда. `always()` заставляет `notify` выполняться при любом исходе — `success`, `failure`, `cancelled` или `skipped`. Дополнительное условие `github.repository == 'Molland/Unity-Farmer-Game'` отсекает зеркало-backup, где тяжёлые задачи пропускаются и оповещение было бы ложным.
3. **Определение упавшей задачи** — шаг `Determine pipeline status` последовательно проверяет `needs.*.result` и записывает имя первой неуспешной задачи в `$GITHUB_OUTPUT` (`stage`). Если все задачи успешны — `stage=none`.
4. **Ручной webhook через `curl`** — отдельного action-обёртки нет: шаг собирает JSON и делает `POST` на `https://api.telegram.org/bot<TOKEN>/sendMessage`. JSON формируется через `jq -n --arg`, поэтому кавычки и переводы строк в тексте не ломают payload (в методичке строка склеивается вручную).
5. **Секреты в логах** — значения передаются только через `env` и маскируются GitHub'ом; шаг проверки печатает `***` вместо токена и chat_id.

### Скриншот — Лог notify: секреты замаскированы звёздочками

![Лог notify: TELEGRAM_BOT_TOKEN = ***, TELEGRAM_CHAT_ID = ***](docs/lr6/notify-masked-log.png)

---

## Шаг 4 — Проверка успешного сценария

### 4.1. Зелёный прогон

Коммит `0d7c390` (задача `notify`) отправлен в `main` — прогон **№27** завершился успешно за 31 мин 49 с:

| Задача | Результат | Время |
|:--|:--|--:|
| `sanity_check` | success | 5 с |
| `run_tests` | success | 7 мин 00 с |
| `build_game` | success | 24 мин 10 с |
| `mirror_repo` | success | 9 с |
| `build_docker_image` | success | 22 с |
| `deploy_to_pages` | success | 17 с |
| **`notify`** | **success** | **2 с** |

Шаг `Determine pipeline status` определил `stage=none`, шаг `Send Telegram notification` получил от Bot API ответ `{"ok":true,...}` (при ошибке `curl --fail-with-body` уронил бы шаг). В Telegram пришло сообщение с автором коммита, веткой, коротким хешем, ссылкой на игру и ссылкой на прогон. Уведомление доставлено на мобильный телефон — на скриншоте видна шторка уведомлений Android.

### Скриншот — Все задачи пайплайна зелёные, включая notify

![Actions: прогон №27, все задачи success](docs/lr6/actions-run-green.jpeg)

### Скриншот — Уведомление об успешной сборке в Telegram

![Telegram: успешная сборка](docs/lr6/telegram-success.jpg)

---

## Шаг 5 — Проверка аварийного сценария

В `sanity_check` временно внесено заведомо ошибочное изменение (коммит `29f1792`): проверка ищет несуществующую папку `ProjectSettings_MISSING` и завершается с кодом 1.

**Замечание по отладке.** Первая попытка «сломать» задачу оказалась неудачной: `exit 1` был помещён в ветку `else`, которая при существующей папке не выполняется, — прогон остался зелёным. Ошибка исправлена, и следующий коммит уронил проверку по-настоящему.

Прогон **№29** завершился за 13 секунд со статусом **failure**:

| Задача | Результат |
|:--|:--|
| `sanity_check` | **failure** |
| `run_tests`, `build_game`, `mirror_repo`, `build_docker_image`, `deploy_to_pages` | skipped (зависимости не выполнены) |
| **`notify`** | **success** |

Задача `notify` запустилась благодаря `if: always()`: `Determine pipeline status` увидел `needs.sanity_check.result == failure`, записал `stage=sanity_check`, и бот отправил сообщение «Сборка Unity-Farmer-Game упала на задаче sanity_check» с автором коммита и ссылкой на лог прогона. Сама задача `notify` при этом осталась зелёной — отправка выполнена успешно.

### Скриншот — Красный прогон: sanity_check упал, зависимые задачи skipped, notify зелёный

![Actions: прогон №29, failure в sanity_check, notify success](docs/lr6/actions-run-failure.jpeg)

### Скриншот — Уведомление о падении в Telegram

![Telegram: сборка упала](docs/lr6/telegram-failure.jpg)

---

## Шаг 6 — Возврат `main.yml` в рабочее состояние

Коммит `d301c13` вернул исходную проверку `ProjectSettings` (файл восстановлен из коммита `0d7c390`, задача `notify` сохранена). Финальный прогон **№30** ([Actions #30](https://github.com/Molland/Unity-Farmer-Game/actions/runs/45898983417)) завершился успешно: все семь задач, включая `notify`, — `success`, и бот снова прислал уведомление об успешной сборке. Пайплайн вернулся в рабочее состояние, история тестовых коммитов сохранена как доказательство проверки обоих сценариев.

---

## Контрольные вопросы

1. **Чем webhook отличается от polling API и какую задачу он решает в CI/CD?**
   При polling клиент сам периодически опрашивает сервер (`getUpdates` в Telegram, периодический запрос статуса сборки): часть запросов бесполезна, а событие всё равно обнаруживается с задержкой до интервала опроса. Webhook — это push: при наступлении события одна система сама отправляет HTTP-запрос на заранее заданный URL другой системы. В CI/CD webhook убирает необходимость «сидеть и обновлять» вкладку Actions: результат прогона сразу уходит в мессенджер, чат-бот, Slack, мониторинг. В данной работе webhook реализован вручную — исходящим `POST`-запросом из задачи `notify` в Telegram Bot API.

2. **Почему токен бота и chat_id нельзя хранить в файле `main.yml` или в коде проекта?**
   Это учётные данные. Репозиторий публичный, а история Git хранит всё навсегда: попав в файл, токен остаётся доступен даже после удаления коммита (клоны, форки, кэши GitHub). Владелец токена может отправлять сообщения от имени бота, читать переписку (`getUpdates`), спамить и выдавать себя за команду проекта. Поэтому значения лежат только в Secrets, подставляются в раннере через `${{ secrets.* }}` и маскируются в логах. При утечке единственное решение — отозвать токен командой `/revoke` у `@BotFather` и выпустить новый.

3. **Какую роль играют `needs` и `if: always()` в задаче `notify`? Что произойдёт с уведомлениями, если убрать `if: always()`?**
   `needs` выстраивает граф зависимостей: `notify` ждёт завершения всех задач и только тогда получает их результаты через `needs.<имя>.result`. `if: always()` снимает стандартное неявное условие `success()`: без него `notify` запускался бы только при успехе всех задач, то есть сообщение о падении не приходило бы именно в тот момент, когда оно нужнее всего. С `always()` задача выполняется при любом исходе, а сама отправка при этом завершается успешно — `notify` остаётся зелёным, хотя пайплайн красный.

4. **Какие поля JSON передаёт метод `sendMessage` и как утилита `curl` отправляет POST-запрос с такой полезной нагрузкой?**
   Обязательные поля — `chat_id` (идентификатор получателя) и `text` (текст сообщения). Дополнительно поддерживаются `parse_mode` (HTML/MarkdownV2), `disable_notification`, `link_preview_options`, `reply_markup` и др. `curl` отправляет запрос методом `POST` с заголовком `Content-Type: application/json` и телом `-d '<json>'`: `curl -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" -H "Content-Type: application/json" -d '{"chat_id":"...","text":"..."}'`. В работе тело собирается через `jq`, а в лог печатается ответ API `{"ok":true,...}`.

---

## Вывод

Пайплайн получил обратную связь: после каждого прогона бот присылает в Telegram сообщение с результатом, именем автора коммита, ссылкой на игру или на лог упавшей задачи. Уведомления работают в обоих сценариях, задача `notify` остаётся зелёной при падении остальных задач, а учётные данные бота не попадают в репозиторий и маскируются в журнале прогона.
