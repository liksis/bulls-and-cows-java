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

Система буде побудована на принципах SOLID та Інверсії Залежностей (DIP), щоб розділити відповідальності та забезпечити гнучкість.

### 2.1. Архітектурні Принципи

* **SRP (Single Responsibility):** Логіка розділена на окремі компоненти: `SecretGenerator` (генерує число), `GuessValidator` (перевіряє коректність вводу), `MoveEvaluator` (рахує биків та корів), `GameDisplay` (введення/виведення у консоль), `GameController` (керує грою).
* **DIP (Dependency Inversion):** `GameController` (високорівневий модуль) не залежатиме від конкретних реалізацій `RandomSecretGenerator` чи `ConsoleGameDisplay` (низькорівневі модулі), а лише від їхніх абстракцій (`SecretGenerator`, `GuessValidator`, `MoveEvaluator`, `GameDisplay`).

### 2.2. Компоненти (Інтерфейси та Класи)

* `model.MoveResult` (record): Представляє результат однієї спроби (кількість биків `bulls` та кількість корів `cows`).
* `model.GameState`: Клас, що зберігає поточний стан гри: секретне число, номер поточної спроби, максимальний ліміт спроб (`15`) та статус завершення.
* `interfaces.SecretGenerator`: Інтерфейс для генерації секретного числа.
  * `generate()`: Повертає рядок із 4 унікальних цифр.
* `service.RandomSecretGenerator` (`implements SecretGenerator`): Реалізація, що генерує випадкове 4-значне число без повторів цифр.
* `interfaces.GuessValidator`: Інтерфейс для перевірки введеного гравцем числа.
  * `isValid(String guess)`: Повертає `true`, якщо рядок містить рівно 4 унікальні цифри.
* `service.FourDigitUniqueValidator` (`implements GuessValidator`): Конкретна реалізація перевірки валідності вводу.
* `interfaces.MoveEvaluator`: Інтерфейс для підрахунку результату ходу.
  * `evaluate(String secret, String guess)`: Повертає `MoveResult` (кількість биків і корів).
* `service.StandardMoveEvaluator` (`implements MoveEvaluator`): Конкретна реалізація правил підрахунку биків та корів.
* `interfaces.GameDisplay`: Інтерфейс для вводу/виводу.
  * `showWelcome()`, `askGuess(int attempt, int maxAttempts)`, `showInvalidInput()`, `showMoveResult(...)`, `showGameOver(...)`.
* `service.ConsoleGameDisplay` (`implements GameDisplay`): Реалізація, що читає ввід гравця та пише повідомлення в консоль.
* `GameController`: Головний клас, що керує грою. Отримує всі залежності (`SecretGenerator`, `GuessValidator`, `MoveEvaluator`, `GameDisplay`) через конструктор.

### 2.3. UML-діаграма (спрощена)

```mermaid
classDiagram
    class Main {
        +main()
    }

    class GameController {
        -SecretGenerator generator
        -GuessValidator validator
        -MoveEvaluator evaluator
        -GameDisplay display
        -int maxAttempts
        +GameController(SecretGenerator, GuessValidator, MoveEvaluator, GameDisplay, int)
        +playGame()
    }

    class SecretGenerator {
        <<interface>>
        +generate() String
    }

    class RandomSecretGenerator {
        +generate() String
    }

    class GuessValidator {
        <<interface>>
        +isValid(String) boolean
    }

    class FourDigitUniqueValidator {
        +isValid(String) boolean
    }

    class MoveEvaluator {
        <<interface>>
        +evaluate(String, String) MoveResult
    }

    class StandardMoveEvaluator {
        +evaluate(String, String) MoveResult
    }

    class GameDisplay {
        <<interface>>
        +showWelcome()
        +askGuess(int, int) String
        +showInvalidInput()
        +showMoveResult(MoveResult)
        +showGameOver(boolean, String)
    }

    class ConsoleGameDisplay {
        +showWelcome()
        +askGuess(int, int) String
        +showInvalidInput()
        +showMoveResult(MoveResult)
        +showGameOver(boolean, String)
    }

    class MoveResult {
        <<record>>
        +int bulls
        +int cows
    }

    Main ..> GameController : creates
    Main ..> RandomSecretGenerator : creates
    Main ..> FourDigitUniqueValidator : creates
    Main ..> StandardMoveEvaluator : creates
    Main ..> ConsoleGameDisplay : creates

    GameController --> SecretGenerator : uses
    GameController --> GuessValidator : uses
    GameController --> MoveEvaluator : uses
    GameController --> GameDisplay : uses

    RandomSecretGenerator ..|> SecretGenerator : implements
    FourDigitUniqueValidator ..|> GuessValidator : implements
    StandardMoveEvaluator ..|> MoveEvaluator : implements
    ConsoleGameDisplay ..|> GameDisplay : implements

    MoveEvaluator ..> MoveResult : returns
```
