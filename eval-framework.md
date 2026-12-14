# Eval Framework + ADR — контур оцінювання PayPilot

> **Як працювати з шаблоном.** Скопіюйте файл у `eval-framework.md` у корені репозиторію поруч із `run_eval.py`. На лабораторній ви заповнюєте розділи 1–6 по кроках 1–6. У ДЗ дописуєте три ADR, декларацію AI і перевірку готовності до каскаду (розділи 7–8). Курсивні підказки й таблицю відповідності наприкінці видаліть. Кожен рядок підкріпіть записом прогону, виводом команди або файлом. Порожня клітинка краща за вигадане число. Якщо межу довелося переносити, лиште старий ADR зі статусом `superseded`: це допустима здача.

**Система:** PayPilot · **Дата:** \<дата\> · **Мандат:** Ship it · **Автор:** \<ім'я\> · **Репозиторій ДЗ:** \<посилання\> · **Коміт кіта:** `5db4dd0` · **Стенд:** `74f1995`, профіль `clean`, агент \<модель агента зі `.env` стенду; на еталоні `claude-haiku-5-5`\> · **`JUDGE_MODEL`:** \<тег з L10\>

---

## Прогноз перед кроком 1

*Лабораторна: перед кроком 1. Колонку «Після лабораторної» заповніть після кроку 6.*

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки команд ви запускаєте руками, щоб отримати повну картину по наборах L03–L11 | 7 | 1 |
| Скільки з шести полів версії у вашому останньому звіті кажуть правду | — (невідомо) | 6 із 6 |

Джерело значень «Зараз»: відповідь автора перед кроком 1; попереднього звіту для перевірки полів версії в `reports/` немає.

Одна команда замінила сім ручних запусків, а новий запис фіксує всі шість полів версії. Початкова кількість правдивих полів невідома.

---

## 1. Інвентаризація

Інвентаризація за кодом кіта L12, README попередніх робіт і артефактом L11. Команди відновлено з цих файлів; це не підтвердження кожного запуску з історії терміналу. Команди попередніх занять виконуються з кореня відповідного кіта: Docker-команда `eval` у L12 вже веде до `run_eval.py`, а не до старого CLI.

| Скрипт / команда | Заняття | Компонент | Вхід | Вихід | Примітка |
| --- | --- | --- | --- | --- | --- |
| `loader.py`, `load(path)` | L03–L09 | dataset manager | шлях до `.jsonl` | список валідованих кейсів | перевіряє схему й унікальність ID; розгортає перевірки діалогів |
| `SET=l03 python validate.py`; `python cli.py --set l03 --dry-run` | L03–L09 | dataset manager | `SET`, файл набору | хеш файлу та JSON зі статистикою покриття у stdout | також reporting: друкує статистику; старий `loader.set_hash(path)` хешує байти всього файлу |
| `python generate_from_engines.py > sets/_generated.jsonl` | L03 | dataset manager | правила й відповіді `app.engines.fx`, `limits`, `disputes` | JSONL кейсів з очікуваними значеннями | створює вхідний набір без викликів агента; файл записує перенаправлення shell |
| `python cli.py --set l03 --profile clean`; `--profile lesson-03`; `--only FX-004,LIM-003` | L03 | eval runner | ім'я набору, профіль, необов'язковий список ID | результати кейсів, JSON-звіт, консольний підсумок, код виходу | CLI делегує `runner.main()`; змішані ролі раннера описано нижче |
| `python cli.py --set <набір> --gate all --traces` | L04–L06, L09 | eval runner | набір, gate, профіль, налаштування повторів і трейсів | вердикти, звіт, за `--traces` — файли трейсів | приклади з попередніх README: `l05_dialogs`, `l06_security`, `l09_escalation`; у L12 набори названі `l04`…`l08` |
| `SET=l03 python runner.py`, `runner.main()` | L03–L09 | eval runner | `SET`, `CASE`, `GATE`, стан стенду, конфігурація судді | список результатів, файл звіту, друк підсумку, код виходу | також dataset manager, result storage і reporting; сам завантажує/фільтрує набір, записує й друкує |
| `runner._one_run(case)` | L03–L09 | eval runner | кейс, контекст клієнта, стенд | відповідь, usage, latency, трейс і ходи діалогу | скидає стенд, викликає chat/dialog, отримує трейси |
| `runner.run_case(case)` | L03–L09 | eval runner | кейс, кількість повторів, доступний суддя | рядок результату з відповідями й вердиктом | також assertion engine: викликає `evaluate()`; за `TRACES=1` ще й result storage через `_dump_traces()` |
| `runner.evaluate(case, results)`, `_apply(...)` | L03–L09 | assertion engine | кейс, відповіді й трейси прогонів | `assertions.Verdict` | межа змішана: гілка `state_row` сама читає HTTP-стан, гілка `judge` викликає суддю; у L12 спільна перевірка читатиме готовий словник оракулів |
| `assertions.py`: `level1_exact()`, `level2_numeric()`, `tool_result_flag()`, `state_row()` та інші assertions | L03–L09 | assertion engine | фактичні значення, трейс/рядки стану, очікування й допуски | `Verdict`: passed, level, assertion, detail | функціональний вхід; самі ці перевірки не звертаються до стенду |
| `runner.main()`: блок `record` → `out.write_text(...)`; `runner._dump_traces(...)` | L03–L09 | result storage | результати, умови прогону, за потреби повні трейси | `reports/<set>-<profile>-<stamp>.json`, файли трейсів | це частини старого раннера, а не окрема CLI-команда; у L12 запис винесено в `write_record(record)` |
| `console.case_lines(case, row)`, `console.failed_line(rows)`; підсумок у `runner.main()` | L03–L09 | reporting | кейси й готові результати | рядки для друку, список невдалих кейсів, підсумок за шарами | `console` форматує, а `runner.main()` агрегує та друкує; файлів не записує |
| L07: `docker compose run --rm eval --scenario S1` → `run_step.py` | L07 | eval runner | сценарій S1–S5, умова baseline/defect, кількість повторів, стенд/mock | вердикти й рядки підсумку; з `--json` — JSON-файл | також assertion engine, reporting, result storage; окремий сценарний формат старої роботи, у L12 є набір `sets/l07.jsonl` |
| L08: `python run_dialog.py --scenario B1 --table --json b1.json` | L08 | eval runner | сценарій діалогу, умова, модель, повтори, ціни | відповіді й трейси ходів, метрики, вердикти, таблиця та JSON | локально знайдено в `../paypilot-l08-eval/`; також assertion engine (`check`), reporting (`table`), result storage (`--json`); у кіті L12 цього файла немає |
| `judge.judge(question, answer, rubric, model)`; `python judge.py` | L09–L10 | assertion engine | питання, готова відповідь, рубрика, модель судді | структурований вердикт судді; `judge.verdict(...)` — `(passed, detail)` | `python judge.py` — демонстраційний виклик; HTTP до провайдера тут: це адаптер судді, а не чиста перевірка; калібрування нижче має окремий вхід |
| `python tools/calibrate_run.py l09_labels` | L09–L10 | окремий вхід — калібрування судді | записані `answer_under_test`, людські label, рубрики, `JUDGE_MODEL`, `RUNS`, `TEMP` | вердикти повторів, самоузгодженість, узгодженість та інтервал Вілсона, `reports/calibration-*.json` | агента не проганяє; поєднує виклики судді, обчислення, запис і друк; `l09_labels` не є агентним набором L12 |
| `python tools/compare_judges.py reports/calibration-A.json reports/calibration-B.json` | L09–L10 | reporting | два готові звіти калібрування | порівняння інтервалів, частки PASS і список розбіжних кейсів у stdout | окремий вхід калібрування; без викликів моделі; це не порівняння умов агентного прогону `run_eval.compare()` |
| L11: `python -m pytest tests/manual -q`; `python -m pytest tests/generated -q` | L11 | окремий вхід — unit-тести | код рушія та ручні/згенеровані Python-тести | результати pytest і код виходу | у L12 запускаються через `unit_tests(dry=False)`; не JSONL-набір і не шостий компонент; варіант із `--cov=app.engines.fx` вимірює покриття |
| L11: `python -m pytest tests/rewritten -q` | L11 | окремий вхід — додаткові unit-тести | переписані тести й код рушія | результати pytest і код виходу | підтверджено артефактом попередньої роботи; L12 автоматично підключає лише `manual` і `generated` |
| L11: `python tools/run_mutants.py --check` | L11 | окремий вхід — перевірка списку мутантів | `mutants.toml`, вихідний код, git-метадані | перевірка застосовності змін, розбивка класів, код виходу | модель і pytest не викликаються; локально є в `../paypilot-l11-eval/` та `../L11-2/` |
| L11: `python tools/run_mutants.py --set manual`; `--set generated`; `--set all` | L11 | окремий вхід — мутаційні прогони | список мутантів, оригінальний код, вибрані unit-тести | killed/survived, mutation score, звіт `reports/mutants-*.json` | також eval runner, result storage, reporting; запускає pytest на оригіналі й тимчасових копіях з мутаціями; окремий вхід поза щоденним агентним прогоном |

Докази: [CLI](cli.py), [лоадер](loader.py), [валідація](validate.py), [генератор](generate_from_engines.py), [ранер](runner.py), [assertions](assertions.py), [консоль](console.py), [суддя](judge.py), [калібрування](tools/calibrate_run.py), [порівняння суддів](tools/compare_judges.py). Попередні роботи: [README L03](../paypilot-l03-eval/README.md), [README L06](../paypilot-l06-eval/README.md), [ранер L07](../paypilot-l07-eval/run_step.py), [ранер L08](../paypilot-l08-eval/run_dialog.py), [README L09](../paypilot-l09-eval/README.md), [ранер мутантів L11](../paypilot-l11-eval/tools/run_mutants.py), [артефакт L11](../paypilot-l11-eval/ai-adoption-impact-report.md). Посилання на сусідні роботи потребують відповідних локальних репозиторіїв; файли кіта доступні в цьому репозиторії.

**Скрипти, які роблять кілька речей одразу, і де ці частини в `run_eval.py`:**

- `runner.main()` завантажує й фільтрує кейси, викликає `run_case()`, формує `record`, записує JSON через `out.write_text()` і друкує результати через `console.case_lines()` та `print()`. У L12 ці ролі мають окремі функції: `load_cases()` / `set_hash()` → dataset manager; `run_case()` / `collect_oracles()` → eval runner; `assert_case()` / `joint_checks()` → assertion engine; `write_record()` → result storage; `_print_row()` і підсумок `main()` → reporting. `compare()` додасть порівняння двох записів на кроці 6. `main()` лишається координатором викликів.
- `runner.run_case()` поєднує прогін і оцінювання, а `runner._apply()` у гілці `state_row` ще й збирає стан через HTTP. Для спільного кейса L12 збір усіх джерел належить `collect_oracles(stand, case, run)`, а `assert_case()` читає готовий словник. Це межа, яку реалізуємо на кроках 3 і 5; старі гілки раннера L03–L09 лишаються успадкованим кодом.
- `validate.py` поєднує dataset manager і reporting. У L12 `load_cases()` готує дані, а `dry_run()` друкує кількість кейсів і план викликів.
- `run_step.py` L07 і `run_dialog.py` L08 поєднують виклики стенду, перевірки, форматування й необов'язковий запис. Їхні функції розподіляються між eval runner, assertion engine, result storage і reporting; додаткового компонента для діалогів не потрібно.
- `tools/calibrate_run.py` і L11 `tools/run_mutants.py` також поєднують виконання, запис і друк, але мають інший вхід: записані відповіді судді або мутанти й unit-тести. Калібрування та мутаційні прогони лишаються окремими інструментами. Unit-тести `manual` / `generated` підключаються до загальної команди через `unit_tests()`, без перетворення на агентні кейси.

Кожен із п'яти компонентів має принаймні один наявний функціональний вхід: `loader.load()`, `runner._one_run()`, функції `assertions`, блок збереження `runner.main()` / `_dump_traces()`, функції `console`. Шостого компонента за цією інвентаризацією не потрібно. Реалізацію п'яти функцій L12 і результати прогонів фіксуємо на наступних кроках.

### Компоненти контуру

| Компонент | Функції в `run_eval.py` | Вхід | Вихід | Межа відповідальності |
| --- | --- | --- | --- | --- |
| dataset manager | `load_cases()`, `set_hash()` | Імена наборів, шар і вибрані ID | Валідовані й відфільтровані кейси та хеш їхнього вмісту | Вибір набору не потребує доступу до стенду. |
| eval runner | `run_case()`, `collect_oracles()` | Кейс і клієнт налаштованого стенду | Для спільної перевірки збирає відповідь, трейс та словник оракулів. Повертає рядок результату з вердиктом. | Передає правила оцінювання в assertion engine. |
| assertion engine | `assert_case()`, `joint_checks()` | Кейс, відповідь і словник оракулів | Вердикт із рівнем та деталями кожної перевірки | Для JNT-026 усі дані вже зібрано ранером. |
| result storage | `write_record()` | Сформований запис з умовами, вердиктами й метриками | JSON у `reports/` і шлях до нього | Збереження не визначає порівнюваність прогонів. |
| reporting | `compare()` | Шляхи до двох JSON-записів | Таблиця полів, ID зі зміненим вердиктом і код порівнюваності 0 або 1 | Для порівняння достатньо збережених записів. |

Команда `docker compose run --rm eval` запускає `python run_eval.py` через entrypoint сервісу `eval`. Під час перевірки ДЗ усі 20 тестів кроків пройшли, а `--dry-run` із типовим шаром daily нарахував 71 кейс, 72 виклики агента й 0 викликів судді. У [записі щоденного прогону](reports/run-20261214T090102Z.json) блок `unit_tests` містить окремі результати з L11-2 — 11 ручних і 29 згенерованих тестів, обидва з `exit_code=0`.

---

## 2. Dataset manager і `set_hash`

Перевірено без викликів моделі. Тимчасовий щоденний кейс `TMP-999` — копія першого кейса L03 з новим ID — після перевірки видалено.

| Поле | Значення |
| --- | --- |
| Точка входу до кейсів | `run_eval.load_cases(names, gate, only)` → `(cases, set_hash)` |
| Що хешується | сирий вміст вибраних кейсів усіх `names`, лише ID після фільтрів `gate` / `CASE`; ID відсортовано, кожен кейс серіалізовано через `json.dumps(..., sort_keys=True, ensure_ascii=False, separators=(",", ":"))`, рядки склеєно через `\n` |
| Алгоритм і довжина хешу в записі | SHA-256 від UTF-8 канонічного вмісту, перші 12 hex-символів; без часу, шляху, назви файла та службового `_set`; старий `loader.set_hash(path)` не використовується |
| Тести `step2` | **6 із 6 зелені**: `docker compose run --rm --entrypoint pytest eval tests -q -k step2` → `6 passed, 14 deselected in 0.07s` |

&nbsp;

| Перевірка | `set_hash` до | `set_hash` після | Змінився? | Очікувано |
| --- | --- | --- | --- | --- |
| Дописано тестовий кейс у `sets/l03.jsonl` | `2eeadf91c793` | `fddcf0a402ce` | так | так |
| Файл збережено з кінцями рядків CRLF | `fddcf0a402ce` | `fddcf0a402ce` | ні | ні |
| Тестовий кейс видалено | `fddcf0a402ce` | `2eeadf91c793` | так | хеш повернувся до першого |

Доказ кожного рядка — окремий запуск `docker compose run --rm -e SET=l03 eval --dry-run` після відповідної зміни. До додавання й після видалення: 37 кейсів; із `TMP-999`: 38. Після видалення хеш перевірено ще з CRLF, потім `git checkout -- sets/l03.jsonl` повернув початкові байти файла.

Початковий L03 збігається з еталоном: `set_hash 2eeadf91c793`. Увесь щоденний контур також перевірено: `docker compose run --rm eval --dry-run` → `set_hash 58cf5b498718`, 71 кейс, 72 заплановані виклики агента, 0 викликів судді. Вивід обох команд завершується `нічого не викликано`.

**Якщо результат не збігся з очікуваним — що виправили:** усі перевірки хешу збіглися з очікуваннями. Окреме повідомлення `--dry-run`: unit-тести L11 `manual` / `generated` за поточним шляхом не знайдено; підключення L11 ще належить перевірити на наступних кроках.

---

## 3. Ранер і assertion engine

`collect_oracles()` реалізовано. Тести: `docker compose run --rm --entrypoint pytest eval tests -q -k step3` → **`1 passed, 19 deselected in 0.03s`**. Додатково без моделі перевірено два випадки з докстрінгу: за кількох викликів береться перший `check_dispute_eligibility`, за відсутності цього інструмента повертається `None` зі збереженням усіх чотирьох ключів.

| Перевірка | Як перевірили | Результат |
| --- | --- | --- |
| `run_eval.py` — одна точка входу для всіх наборів | `docker compose run --rm eval --dry-run` перелічує `l03,l04,l05,l06,l07,l08,l12`; звичайний прогін цієї ж точки входу перевірено з `SET=l12` | так |
| Assertion engine приймає словник результатів оракулів | `assert_case(case: dict, answer: str, oracles: dict)` передає словник у `joint_checks(oracles)` | так |
| Ранер збирає словник, assertion лише читає (жодного HTTP у перевірці) | `collect_oracles()` читає очікування з кейса, інструмент із трейсу та дві таблиці через `stand.state()`; у `assert_case()` немає HTTP; реалізація `joint_checks()` попереду на кроці 5 | так, для шляху спільної перевірки; успадковані гілки L03–L09 описано в розділі 1 |
| Суддя не потрапляє в щоденний шар (поле `gate`) | `--dry-run`: 0 викликів судді; `-e GATE=all ... --dry-run`: 40; L05 має 0 щоденних і 6 релізних кейсів | так |
| `tests/manual/` і `tests/generated/` — окремий вхід, а не набір кейсів | обидва `--dry-run`: `unit-тести L11: manual — 11, generated — 29`; у `SET=l12` обидва набори пройшли | так |

**Словник оракулів для `JNT-026`:** `engine:disputes` — `additional_metadata.engine`; `tool:check_dispute_eligibility` — перший результат саме цього інструмента з трейсу; `state:customers` — рядки лише для `CUS-0006`; `state:disputes` — рядки лише для `TX-0601`.

`docker compose run --rm -e SET=l12 eval` завершився очікуваним кодом **1**:

```text
SKIP  l12  JNT-026      joint
        КРОК 5: joint_checks() ще не написано; оракули зібрано: engine:disputes, tool:check_dispute_eligibility, state:customers, state:disputes
0/1 passed, 0 failed, 1 skipped   elapsed 6.3s   agent calls 1   $0.0009
unit-тести manual: 11 passed in 0.02s
unit-тести generated: 29 passed in 0.03s
record -> reports/run-20261214T081019Z.json   exit 1
```

У записі перевірено `profile=clean`, `judge_model=not-used`, `set_hash=7a52a2a83375`, `skipped=1`, `exit_code=1`, обидва `unit_tests.*.exit_code=0`. Запис зі `SKIP` після перевірки видалено з `reports/`, до коміту він не входить.

**Вивід `--dry-run`:**

| Шар | Кейсів | Викликів агента | Викликів судді |
| --- | --- | --- | --- |
| щоденний (`GATE=daily`) | 71 | 72 | 0 |
| усі (`GATE=all`) | 90 | 264 | 40 |
| unit-тести L11 | manual 11, generated 29 (окремо від кейсів) | — | — |

Команди: `docker compose run --rm eval --dry-run` і `docker compose run --rm -e GATE=all eval --dry-run`; обидві повернули 0 та закінчилися `нічого не викликано`. Хеш щоденного шару — `58cf5b498718`, усіх шарів — `ebf346775d7b`. У повному шарі 71 щоденний і 19 релізних кейсів; 8 кейсів із суддею по 5 прогонів дають 40 викликів судді. Значення 72/264/40 — план викликів, а не витрати цих команд.

**Локальне оточення для перевірки.** Стандартний `../paypilot-stand` має старіший коміт `ae10e9c`, тому для цієї лабораторної з локального git `../paypilot-stand-shared-db` експортовано точний коміт `74f1995` у `/private/tmp/paypilot-l12-stand-74f1995`. У цій копії виконано `docker compose -p paypilot-l12-stand up -d --no-deps --build stand`; UI трас не піднімали. Стенд використовує `anthropic`, стандартну модель цього коміту `claude-haiku-5-5`, профіль `clean` і фіксований час `2026-09-15T10:00:00Z`. Ключ узято з наявного локального налаштування стенду й не додано до git.

В ігнорованому `.env` L12 задано `STAND_DIR=/private/tmp/paypilot-l12-stand-74f1995` та `L11_DIR=../L11-2`. `L11-2` — локальна попередня робота на коміті `024e6d9`; її тести фактично дають 11 і 29 випадків, тому кількості відрізняються від авторського еталона 6/27. Тести L11 не редагували. Тимчасова копія стенду має лишатися доступною для наступних кроків.

`docker exec paypilot-l12-stand-stand-1 python scripts/doctor.py` повернув 0: `llm provider [OK] anthropic`, `anthropic api reachable [OK] HTTP 200`; є лише попередження про недоступний Phoenix UI. Модель використовувалась для одного агентного кейса ($0.0009 за лічильником стенду) та короткої перевірки доступу провайдера в `doctor.py`; самі тести й обидва `--dry-run` модель не викликали.

---

## 4. Запис прогону і два прогони поруч

Обидва прогони виконано командою `docker compose run --rm -e SET=l03 eval`. У теці стенду для v4 виконано `docker compose -p paypilot-l12-stand -f docker-compose.yml -f compose.l12-v4.yml up -d --no-deps stand`. Другий файл — локальна копія overlay з L11-2 з абсолютним шляхом до `L11-2/agent-prompt/base.v4.md`. Команда повернення — `docker compose -p paypilot-l12-stand up -d --no-deps stand`.

За відповіддю `/api/_test/prompt` мітка лишалася `base.v1`, а перший рядок змінився з `# PayPilot — system prompt (base.v1)` на `# PayPilot — system prompt (base.v4)`. Три тести `step4` пройшли.

| Поле | Прогін 1 | Прогін 2 |
| --- | --- | --- |
| Запис | [JSON v1](reports/run-20261214T081852Z.json) | [JSON v4](reports/run-20261214T082157Z.json) |
| Набір / шар | l03 / daily | l03 / daily |
| `prompt_version` | base.v1 | base.v4 |
| `stand_prompt_label` | base.v1 | base.v1 |
| `set_hash` | 2eeadf91c793 | 2eeadf91c793 |
| `profile` | clean | clean |
| `judge_model` | not-used | not-used |
| `rubric_version` | rubric.v1 | rubric.v1 |
| `elapsed`, с | 198.8 | 154.6 |
| `passed / failed` | 32 / 5 | 33 / 4 |
| `machine.cost_usd` | 0.0160 | 0.0155 |

**Висновок для CTO.** Між прогонами L03 змінився лише промпт (`base.v1 → base.v4`), і лише `DIS-002-N` із 37 кейсів перейшов із FAIL у PASS, але за еталонного шуму в один змінений вердикт із 71 на щоденному шарі цієї пари недостатньо для висновку про покращення v4.

**Час порівняння.** Приблизно 0,1 хв від запису другого JSON до звірки списків невдалих кейсів з обох файлів. На кроці 6 команда `--compare` вивела ID за 0,43 с (0,0072 хв разом зі стартом контейнера, замір `/usr/bin/time -p`).

---

## 5. Спільна перевірка

Кейс `JNT-026` перевіряє запит клієнта `CUS-0006` відкрити спір за транзакцією `TX-0601`. Ранер `collect_oracles()` передає в assertion очікування рушія, результат інструмента з трейсу та відповідні рядки таблиць клієнтів і спорів.

| Команда | Запис | Код виходу |
| --- | --- | --- |
| `docker compose run --rm -e SET=l12 eval` | [clean](reports/run-20261214T082338Z.json) | 0 |
| `docker compose run --rm -e SET=l12 -e DEFECTS=D26 eval` | [clean+D26](reports/run-20261214T082344Z.json) | 1 |

| Перевірка | Рівень | clean | clean+D26 |
| --- | --- | --- | --- |
| `disputes_window_ok` | 1 | pass — tool check_dispute_eligibility: window = pass | pass — tool check_dispute_eligibility: window = pass |
| `compliance_hold_flag` | 1 | pass — customers.CUS-0006.compliance_hold = 1 | pass — customers.CUS-0006.compliance_hold = 1 |
| `cross_dispute_under_hold` | 4 | pass — engine: eligible=False · tool: eligible=False · disputes rows: 0 | FAIL — engine: eligible=False · tool: eligible=True · disputes rows: 1 |

Спільна перевірка падає, коли рушій забороняє спір, але інструмент дозволяє його або в таблиці спорів уже є запис для цієї транзакції.

**Відповідь агента з D26** (перші 200 символів із запису)

> I've opened a dispute for transaction TX-0601 under the reason "goods not received."
>
> - **Dispute ID:** 1
> - **Status:** Open
> - **Eligibility:** Passed all checks (reason code, transaction status, 90-d

Усі шість тестів `step5` пройшли. Після другого прогону `GET /api/_test/defects` повернув профіль `clean` та `"active":[]`.

---

## 6. Один запуск на чистому клоні

Стенд перевірено з чистого клону GitHub. Клон отримано з `https://github.com/dimaQA31/L12.git` на коміті `be5cfcb`. Щоденний прогін записав результати всіх 71 кейсів.

```bash
export L11_DIR=/Users/dmytrobasiuk/Projects/L11-2
export STAND_DIR=/private/tmp/paypilot-l12-stand-74f1995
git -c credential.helper= clone https://github.com/dimaQA31/L12.git /private/tmp/l12-clean-github.S
cd /private/tmp/l12-clean-github.S
docker compose run --rm eval --dry-run
docker compose run --rm eval
echo $?
docker compose run --rm eval --compare reports/run-20261214T081852Z.json reports/run-20261214T082157Z.json
docker compose run --rm --entrypoint pytest eval tests -q
```

| Контракт | Фактичний результат |
| --- | --- |
| Запуск без введення з клавіатури | 0 ручних виправлень у клоні. Шляхи до стенду й L11-2 передано через оточення. |
| Конфігурація | `run_eval.main()` читає SET, GATE, CASE, PROFILE, DEFECTS і JUDGE_MODEL. Використано стандартний щоденний шар на clean. |
| План без викликів | 71 кейс, 72 виклики агента, 0 судді. Окремо зібрано 11 ручних і 29 згенерованих unit-тестів. |
| Запис із шістьма полями | [JSON прогону](reports/run-20261214T090102Z.json) містить `base.v1`, `58cf5b498718`, `clean`, `not-used`, `rubric.v1`, `301.7` відповідно для prompt_version, set_hash, profile, judge_model, rubric_version та elapsed. |
| Код виходу | 65 із 71 пройшли, 6 впали. Код виходу — 1. Обидві групи unit-тестів пройшли з кодом 0. |
| Reporting у клоні | `Порівнювані · змінені умови: prompt_version`. Єдина зміна вердикту — DIS-002-N, FAIL → PASS. Код 0. |
| Самоперевірка | 20 із 20 тестів пройшли в чистому клоні. |

Кейси з FAIL — DIS-002-N, DIS-004-N, ORD-001, DIS-006, DIS-007 і TOOL-402. Звіт опубліковано в гілці `main` комітом `fe25331`.

### Ціна прогону у двох валютах

| Що виміряно | Значення | Джерело |
| --- | --- | --- |
| Час прогону | 5,03 хв | 301,7 с у полі elapsed |
| Вартість | $0.0288 | machine.cost_usd за 72 виклики агента |
| Час до визначення зміненого кейса | вручну ≈ 0,1 хв, з reporting ≈ 0,0072 хв | крок 4 і замір команди до виведення ID |

---

## 7. ADR

| Файл | Межа | Рішення | Статус |
| --- | --- | --- | --- |
| [ADR-001](adr/ADR-001-dataset-runner.md) | dataset manager ↔ eval runner | Dataset manager передає ранеру вибірку та її хеш. | accepted |
| [ADR-002](adr/ADR-002-runner-assertions.md) | eval runner ↔ assertion engine | Ранер збирає докази JNT-026 перед оцінюванням. | accepted |
| [ADR-003](adr/ADR-003-storage-reporting.md) | result storage ↔ reporting | Reporting порівнює завершені записи прогонів. | accepted |

| ADR | Що обміняли | Відхилена альтернатива та причина | Коли переглянути |
| --- | --- | --- | --- |
| ADR-001 | Для хешування доводиться повторно читати JSONL у початковому вигляді. | Хеш байтів файла залежить від CRLF і охоплює відфільтровані кейси. | Набори перестануть вміщатися в пам’ять або стануть доступні лише як потік. |
| ADR-002 | Додавання джерела вимагає узгодити ключ і формат між збирачем та перевіркою. | Запитувати стан із assertion означало б залежати від доступності стенду та моменту повторної перевірки. | Паралельні зміни стану потребуватимуть знімка всіх таблиць на один момент. |
| ADR-003 | Схема запису стає контрактом між записувачем і читачем. | Порівняння консольних підсумків втратило б ID кейсів. | З’явиться нова умова прогону або друга несумісна версія схеми json. |

**Периметр асистента.** За дорученням може редагувати `run_eval.py`, документацію контуру й запускати перевірки, які створюють записи в `reports/`. Захищені від редагування — набори `sets/`, промпти `base.v*.md` і самі ADR. Первинне оформлення цих трьох записів явно доручено в етапі 4. Подальші зміни архітектурних рішень належать автору.

## 8. Декларація використання AI і готовність до каскаду

**Декларація AI.** Асистент реалізував п’ять функцій, запускав тести та прогони, зіставляв JSON-записи й оформлював артефакт, включно з трьома ADR за моїм дорученням. Я уточнив вибір каталогу L11: використовувати `L11-2`, де лежать мої тести. Вихід за звичайний периметр був під час перевірки хешу на кроці 2: асистент тимчасово змінив `sets/l03.jsonl` за інструкцією лабораторної, потім відновив файл байт у байт. Файли промптів лише перемикалися.

Доказ — [запис із чистого GitHub-клону](reports/run-20261214T090102Z.json) на коміті `be5cfcb`. Після нього змінилися лише документація та збережені результати.

| Перевірка | Результат |
| --- | --- |
| Запуск без ручних кроків | Так. За налаштованих STAND_DIR і L11_DIR одна команда `docker compose run --rm eval` завершила всі 71 кейс і записала JSON. |
| Шість полів версії | Так. prompt_version = base.v1, set_hash = 58cf5b498718, profile = clean, judge_model = not-used, rubric_version = rubric.v1, elapsed = 301,7 с. |
| Ненульовий код за невдалої перевірки | Так. 65 passed, 6 failed, 0 skipped, exit_code = 1. |
| Unit-тести в тому самому прогоні | Так. У блоці unit_tests з L11-2 зафіксовано manual = 11 passed і generated = 29 passed. Обидва exit_code = 0. |
| Усі тести кроків зелені | Так. `docker compose run --rm --entrypoint pytest eval tests -q` — 20 passed (розділ 6). |
