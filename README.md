# MathKidsApp

iOS-приложение с играми и упражнениями по математике, профилями детей и статистикой занятий.

## Локальный запуск

Откройте [проект](MathKidsApp.xcodeproj), выберите схему `MathKidsApp` и
запустите приложение на симуляторе или устройстве. Цель проекта — iOS 15.5 и выше.

## Проверки

```sh
xcodebuild -project MathKidsApp.xcodeproj -scheme MathKidsApp -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
python3 scripts/check-doc-links.py
```

Для ручной проверки создайте тестовый профиль, завершите упражнение и повторно
откройте приложение, чтобы убедиться в сохранности результата.

## Документация

[Оглавление документации](docs/README.md).
