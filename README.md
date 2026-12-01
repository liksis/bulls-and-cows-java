# Проєкт “Консольна гра «Бики і корови»

## 1. Вимоги 

### 1.1. Загальні правила
* **Мета:** Відгадати секретне 4-значне число, загадане Комп’ютером, за обмежену кількість спроб (15 спроб).
* **Гравці:** Гравець (Людина) проти 1 Комп’ютер.
* **Перемога:** Гравець виграє, якщо він вгадує всі 4 цифри на своїх точних позиціях до вичерпання ліміту спроб.
* **Поразка:** Гравець програє, якщо він використав усі 15 спроб, але так і не відгадав загадане число.
* **Нічия:** Не передбачена правилами гри.

### 1.2. Ігрові Сутності
* **Секретне число :** Рядок із 4 унікальних цифр від `0` до `9`. Цифри не можуть повторюватися; перша цифра може бути `0`.
* **Підрахунок результату спроби:**
  * **Бик (Bull):** Цифра із припущення гравця є в секретному числі і стоїть на **тій самій позиції**.
  * **Корова (Cow):** Цифра із припущення гравця є в секретному числі, але стоїть на **іншій позиції**.
* **Лічильник спроб:** Максимальна кількість валідних спроб — `15`. Некоректний ввід (літери, менше/більше 4 цифр, повтори цифр) не спалює спробу.

### 1.3. Ігровий Процес
1. Гра починається. Комп'ютер генерує випадкове 4-значне число з унікальних цифр.
2. Починається ігровий цикл (до 15 спроб):
3. **Хід Гравця:**
   * Гравець бачить номер поточної спроби та вводить у консоль свій варіант 4-значного числа.
   * Система перевіряє коректність вводу (рівно 4 цифри без повторень). Якщо ввід некоректний — виводиться повідомлення про помилку, і гравець вводить число заново.
4. **Перевірка Комп'ютером:**
   * Комп'ютер порівнює введене число із загаданим і підраховує кількість «биків» та «корів».
   * Система виводить результат спроби у консоль.
5. **Визначення завершення гри:**
   * Якщо отримано `4 бики` — гра зупиняється, Гравець оголошується переможцем.
   * Якщо спроби закінчилися, а число не вгадане — гра зупиняється, Комп'ютер виводить загадане число та оголошує поразку.
   * В іншому випадку лічильник спроб збільшується на `1`, і гра повертається до кроку 3.

### 1.4. Поза скоупом (Scope)
У цій простій імплементації **ВІДСУТНІ**:
* База даних, збереження історії ігор або таблиця рекордів у файлах.
* Мережева гра (мультиплеєр) або REST API.
* Налаштування довжини числа (гра фіксована на 4 цифрах).
* Режим «AI-відгадувач» (коли число загадує людина, а відгадує комп'ютер).

## 2. Дизайн Системи (Проєктування)

Система спроєктована за принципами SOLID (зокрема **SRP** та **DIP**), щоб відокремити правила гри та обчислення від консольного вводу/виводу й забезпечити легке тестування.

### 2.1. Виділені відповідальності (SRP)

Кожен компонент програми має лише одну відповідальність і одну причину для змін:

* **Правила гри (`GameRules` → `BullsAndCowsRules`):** зберігає константи (довжина числа `4`, ліміт спроб `15`), перевіряє коректність вводу, рахує биків і корів та визначає перемогу або завершення гри. Змінюється лише тоді, коли змінюються правила.
* **Генерація секретного числа (`SecretGenerator` → `RandomSecretGenerator`):** створює випадкове 4-значне число з унікальних цифр. Змінюється лише при зміні алгоритму генерації.
* **Гравець (`Player` → `HumanPlayer`):** джерело ходів (зчитує припущення користувача). Змінюється, якщо змінюється спосіб отримання ходу (наприклад, додавання AI-гравця).
* **Виведення повідомлень (`GameDisplay` → `ConsoleGameDisplay`):** відповідає лише за показ підказок та результатів користувачу. Змінюється при зміні формату тексту або перенесенні гри з консолі в інший інтерфейс.
* **Стан поточної гри (`GameState`):** простий клас-контейнер, що зберігає загадане число та лічильник використаних спроб.
* **Результат одного припущення (`GuessResult`):** незмінний об'єкт (`record`), що зберігає кількість биків (`bulls`) та корів (`cows`).
* **Керування ходом гри (`GameController`):** оркеструє ігровий цикл, поєднуючи всі компоненти без прив'язки до деталей консолі чи генерації чисел.
* **Складання програми (`Main`):** точка входу, яка створює всі конкретні об'єкти та запускає гру.

### 2.2. Інтерфейси та їхні методи

* **`GameRules`** — правила гри та обчислення:
  * `getSecretLength() : int` — повертає довжину секретного числа (`4`).
  * `getMaxAttempts() : int` — повертає максимальну кількість спроб (`15`).
  * `isValidGuess(String guess) : boolean` — перевіряє, чи містить рядок рівно 4 унікальні цифри.
  * `evaluate(String secret, String guess) : GuessResult` — порівнює секретне число з припущенням гравця та повертає кількість биків і корів.
  * `isWin(GuessResult result) : boolean` — повертає `true`, якщо отримано `4` бики.
  * `hasAttemptsLeft(GameState state) : boolean` — повертає `true`, якщо використані спроби ще не досягли ліміту (`15`).
* **`SecretGenerator`** — генерація секретного числа:
  * `generate(int length) : String` — повертає рядок заданої довжини з неповторюваних цифр.
* **`Player`** — постачальник припущень:
  * `getGuess() : String` — повертає чергове введене гравцем число (перевірку коректності виконує `GameRules`).
* **`GameDisplay`** — виведення інформації:
  * `showWelcome(int secretLength, int maxAttempts)` — виводить привітання та умови гри.
  * `showAttemptPrompt(int currentAttempt, int maxAttempts)` — виводить запрошення до вводу поточного ходу.
  * `showInvalidGuess(int secretLength)` — повідомляє про некоректний формат введеного числа.
  * `showFeedback(GuessResult result)` — виводить підказку з кількістю биків та корів.
  * `showWin(String secret, int attemptsUsed)` — виводить повідомлення про перемогу.
  * `showLoss(String secret)` — виводить повідомлення про поразку та розкриває загадане число.

### 2.3. Конкретні класи

* **`BullsAndCowsRules`** (реалізує `GameRules`) — містить константи `SECRET_LENGTH = 4` та `MAX_ATTEMPTS = 15`; реалізує чисту логіку перевірок і підрахунку без вводу/виводу.
* **`RandomSecretGenerator`** (реалізує `SecretGenerator`) — приймає об'єкт `Random` через конструктор (що дозволить фіксувати `seed` у тестах) і генерує число з унікальних цифр.
* **`HumanPlayer`** (реалізує `Player`) — приймає `Scanner` через конструктор і зчитує рядок, введений користувачем з консолі.
* **`ConsoleGameDisplay`** (реалізує `GameDisplay`) — приймає `PrintStream` через конструктор і друкує всі ігрові повідомлення в консоль.
* **`GameState`** — зберігає поля `secret` (загадане число) та `attemptsUsed` (кількість використаних спроб).
* **`GuessResult`** (`record`) — незмінний об'єкт даних із полями `int bulls` та `int cows`.
* **`GameController`** — зберігає посилання на 4 інтерфейси (`SecretGenerator`, `GameRules`, `Player`, `GameDisplay`) і керує ігровим циклом.
* **`Main`** — створює екземпляри всіх сервісів, передає їх у `GameController` і викликає метод `play()`.

### 2.4. UML-діаграма класів

```mermaid
classDiagram
    class Main {
        +main(String[] args)$ void
    }

    class GameController {
        -SecretGenerator secretGenerator
        -GameRules rules
        -Player player
        -GameDisplay display
        +GameController(SecretGenerator, GameRules, Player, GameDisplay)
        +play() void
    }

    class GameState {
        -String secret
        -int attemptsUsed
        +getSecret() String
        +getAttemptsUsed() int
        +incrementAttempts() void
    }

    class GuessResult {
        <<record>>
        +int bulls
        +int cows
    }

    class SecretGenerator {
        <<interface>>
        +generate(int length) String
    }

    class GameRules {
        <<interface>>
        +getSecretLength() int
        +getMaxAttempts() int
        +isValidGuess(String guess) boolean
        +evaluate(String secret, String guess) GuessResult
        +isWin(GuessResult result) boolean
        +hasAttemptsLeft(GameState state) boolean
    }

    class Player {
        <<interface>>
        +getGuess() String
    }

    class GameDisplay {
        <<interface>>
        +showWelcome(int secretLength, int maxAttempts) void
        +showAttemptPrompt(int currentAttempt, int maxAttempts) void
        +showInvalidGuess(int secretLength) void
        +showFeedback(GuessResult result) void
        +showWin(String secret, int attemptsUsed) void
        +showLoss(String secret) void
    }

    class RandomSecretGenerator {
        -Random random
        +RandomSecretGenerator(Random random)
        +generate(int length) String
    }

    class BullsAndCowsRules {
        -int SECRET_LENGTH$
        -int MAX_ATTEMPTS$
        +getSecretLength() int
        +getMaxAttempts() int
        +isValidGuess(String guess) boolean
        +evaluate(String secret, String guess) GuessResult
        +isWin(GuessResult result) boolean
        +hasAttemptsLeft(GameState state) boolean
    }

    class HumanPlayer {
        -Scanner scanner
        +HumanPlayer(Scanner scanner)
        +getGuess() String
    }

    class ConsoleGameDisplay {
        -PrintStream out
        +ConsoleGameDisplay(PrintStream out)
        +showWelcome(int secretLength, int maxAttempts) void
        +showAttemptPrompt(int currentAttempt, int maxAttempts) void
        +showInvalidGuess(int secretLength) void
        +showFeedback(GuessResult result) void
        +showWin(String secret, int attemptsUsed) void
        +showLoss(String secret) void
    }

    Main ..> GameController : creates
    Main ..> RandomSecretGenerator : creates
    Main ..> BullsAndCowsRules : creates
    Main ..> HumanPlayer : creates
    Main ..> ConsoleGameDisplay : creates

    GameController --> SecretGenerator : uses
    GameController --> GameRules : uses
    GameController --> Player : uses
    GameController --> GameDisplay : uses
    GameController ..> GameState : creates

    RandomSecretGenerator ..|> SecretGenerator : implements
    BullsAndCowsRules ..|> GameRules : implements
    HumanPlayer ..|> Player : implements
    ConsoleGameDisplay ..|> GameDisplay : implements

    GameRules ..> GuessResult : returns
    GameDisplay ..> GuessResult : uses
