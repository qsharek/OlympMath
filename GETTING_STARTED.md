# 🚀 Быстрый старт

## Для чайников: Как запустить приложение

### 1️⃣ Подготовка

Убедись что установлены:
```bash
flutter --version
dart --version
```

Должны показать версии. Если нет - установи Flutter: https://flutter.dev/docs/get-started/install

### 2️⃣ Клонирование репо

```bash
git clone git@github.com:qsharek/OlympMath.git
cd OlympMath
```

### 3️⃣ Установка зависимостей

```bash
flutter pub get
```

### 4️⃣ Запуск приложения

#### 🌐 На Web (самый простой способ)
```bash
flutter run -d chrome
```

Приложение откроется в Chrome!

#### 📱 На Android эмуляторе
```bash
flutter run -d android
```

#### 📱 На iPhone симуляторе (только Mac)
```bash
open -a Simulator
flutter run -d ios
```

#### 🖥️ На macOS
```bash
flutter run -d macos
```

## 🐛 Решение проблем

### "flutter: command not found"
Добавь Flutter в PATH:
```bash
export PATH="$PATH:~/flutter/bin"
```

### "No devices found"
Запусти эмулятор:
- Android: Открой Android Studio → Device Manager → Run device
- iOS: `open -a Simulator`

### "Pod install failed"
```bash
cd ios
pod install --repo-update
cd ..
flutter pub get
```

### "Build failed on Windows"
```bash
flutter clean
flutter pub get
flutter run -d windows
```

## 📂 Структура папок

```
OlympMath/
├── lib/              # Исходный код приложения
│   ├── screens/     # Все экраны
│   ├── models/      # Модели данных
│   ├── services/    # Бизнес-логика
│   └── main.dart    # Запуск приложения
├── pubspec.yaml     # Зависимости проекта
├── README.md        # Документация
└── test/            # Тесты
```

## 🎮 Как использовать приложение

1. **Главная** - вся страница с темами
2. **Поиск** - ищи примеры по названию
3. **Профиль** - смотри статистику
4. **Закладки** - сохраняй важные примеры
5. **Параметры** - темный режим, язык

## 🔥 Горячие команды

```bash
r       # Горячая перезагрузка (сохраняет состояние)
R       # Полная перезагрузка (сбрасывает состояние)
q       # Выход из приложения
d       # Detach (оставить приложение работать)
```

## 📝 Как добавить свой пример

1. Открой `lib/services/examples_service.dart`
2. Добавь новый пример в список:
```dart
MathExample(
  id: 'unique_id',
  title: 'Название примера',
  description: 'Описание',
  topic: 'Алгебра',
  subtopic: 'Уравнения',
  content: 'Полное решение',
  difficulty: 'Средний',
  author: 'Твое имя',
)
```
3. Горячая перезагрузка (r) - готово!

## 🤝 Как внести изменения

```bash
# Создай новый branch
git checkout -b feature/my-feature

# Сделай изменения и закомитирай
git add .
git commit -m "Описание изменений"

# Загрузи на GitHub
git push origin feature/my-feature

# На GitHub создай Pull Request
```

## 🚀 Сборка для релиза

### Web
```bash
flutter build web --release
```

### Android APK
```bash
flutter build apk --release
```

### iOS
```bash
flutter build ios --release
```

---

**Если что-то не работает - напиши Issue! 💬**
