# Editors — Role and Capability Map

## Паспорт

| Поле | Значение |
|---|---|
| **Документ** | Editors — Role and Capability Map |
| **Путь** | `Editors/README.md` |
| **Статус** | Working Navigation |
| **Тип** | Навигационная карта действующих ролей и capabilities |
| **Нормативная сила** | Не создаёт роли и не заменяет role documentation, VIA Protocol или решение Owner |
| **Владелец постоянных решений** | Owner |

Эта карта отвечает на два вопроса:

1. Как называется уже существующая роль или capability?
2. Куда направить конкретный вопрос, не придумывая нового Editor?

Если нужного имени нет в карте, локальном VIA handoff или действующей role documentation, новую роль не создают. Coach возвращает `BLOCKED` с точным отсутствующим capability / authority и маршрутизирует вопрос Owner либо Publication Master.

---

# 1. Управление и координация

| Каноническое имя | Функция | Граница |
|---|---|---|
| **Owner** | Утверждает Portfolio, material decisions, постоянную authority и архитектуру | Не является профильным Editor |
| **Strategy Editor / Strategist** | Владеет Portfolio, Content Horizon и Content Intelligence | Не ведёт VIA, Draft или текущий production cycle |
| **Editorial Coach** | Принимает закрытый Portfolio handoff, ведёт VIA, выбирает необходимые capabilities и интегрирует результаты | Не переоткрывает Strategy и не заменяет профильных Editors |
| **Publication Master** | Рассматривает bounded cross-role, VIA-wide и system-level вопросы Publication System | Не принимает обычный operational ownership конкретного VIA |
| **Project Overview** | Маршрутизирует cross-project и cross-system вопросы | Не является Editor Publication System |

Точки входа:

- [Editorial Coach](Coach/README.md)
- [Publication Master](Master/README.md)

---

# 2. Создание и проверка материала

| Каноническое имя | Тип | Функция |
|---|---|---|
| **Longform Editor** | Производящая роль | Создаёт цельный Draft и выполняет Revision |
| **Literary Editor** | Селективная независимая capability | Проверяет композицию, движение, язык, ритм и повторяющиеся literary / AI patterns |
| **Theology Editor** | Селективная независимая capability | Проверяет богословскую устойчивость, работу с Писанием, предел утверждений и пастырские последствия |
| **Reader capability / Reader Board** | Селективная диагностическая capability | Проверяет читательское восприятие, понятность, доверие, ложные обещания и риск обвиняющего тона |
| **SEO capability / SEO Editor** | Селективная capability | Проверяет search intent, обнаружимость, metadata, slug, labels и внутренние ссылки |

Точка входа Longform:

- [Longform Editor](Longform/README.md)

Если у селективной capability нет отдельного действующего permanent package, её природа не достраивается по памяти. Конкретный VIA должен дать точный bounded handoff, вход, пределы и Result Contract.

---

# 3. Research не является новым Editor

**Research Lab / исследовательское направление In Profundo** — отдельная upstream-система для нового исследования библейских текстов, понятий, терминов, языковых и исторических вопросов.

Различение:

```text
Нужно добыть новое evidence или исследовать корпус
→ Research Lab

Evidence уже получено; нужно проверить богословское применение
→ Theology Editor

Закрытый результат нужно превратить в статью
→ Editorial Coach → Longform Editor
```

Не создавать названия вроде:

- `Dialogical Editor`;
- `Research Dialogue Editor`;
- `Portfolio Editor`;
- `Notion Editor`;
- `Calendar Editor`.

---

# 4. Публикация, платформы и форматы

| Каноническое имя | Функция |
|---|---|
| **Publication System** | Final Preparation → Publication → Verification → Handoff; это система, а не отдельный Editor |
| **Telegram Editor** | Самостоятельный Telegram-контент в пределах платформенного задания |
| **Facebook Editor** | Самостоятельный Facebook-контент и серии |
| **Microformats capability** | Карты, короткие форматы и другие производные объекты |
| **Visual Editor 01 / Visual Editor 02** | Визуальные решения в пределах действующего пакета и задания |

Точки входа:

- [Telegram](Telegram/)
- [Facebook](Facebook/)
- [Microformats](Microformats/)
- [Visual 01](Visual01/)
- [Visual 02](Visual02/)

Платформенная capability не определяет Portfolio и не переписывает Final Text основной статьи.

---

# 5. Быстрая маршрутизация

| Вопрос | Канонический адресат |
|---|---|
| Нужна ли тема и какое место она занимает? | Strategist |
| Как провести один или несколько материалов через цикл? | Editorial Coach |
| Кто создаёт или перерабатывает статью? | Longform Editor |
| Нужна независимая литературная проверка? | Literary Editor |
| Есть богословский риск или вопрос применения Писания? | Theology Editor |
| Нужно понять, как материал услышит читатель? | Reader capability / Reader Board |
| Нужны search intent или publication metadata? | SEO capability / SEO Editor |
| Нужно новое исследовательское evidence? | Research Lab |
| Возник повторяющийся конфликт ролей или VIA-wide вопрос? | Publication Master |
| Требуется новая постоянная роль или authority? | Owner |

---

# 6. Статусы не создаются этой картой

Каждый документ использует только свой canonical status language:

- VIA Lifecycle Status: `Active | Closed | Archived`;
- VIA Step Status: `- | 0 | +`;
- Coach Result Contract: `COMPLETE | BLOCKED`;
- Portfolio readiness и решения — только формулировки действующего Portfolio.

Название ветки чата, удобное разговорное описание или новый термин не создают роль, capability, status либо authority.
