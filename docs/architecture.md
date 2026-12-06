# Архитектура MathKidsApp

SwiftUI-интерфейс входит через [MathKidsApp](../App/MathKidsApp.swift) и
использует [AppRouter](../App/AppRouter.swift), модели, ViewModels и сервисы
генерации заданий, подсчёта наград и воспроизведения звука.

## Данные и интеграции

[Профили](../Services/ProfileStore.swift) и [статистика](../Services/StatsStore.swift)
хранятся в UserDefaults устройства. [Настройки](../Services/SettingsStore.swift)
также сохраняются локально. При включении соответствующей настройки приложение
может синхронизировать настройки через [iCloud Key-Value Store](../Services/ICloudKeyValueSync.swift).
Собственного серверного API и связи прогресса с FamilyQuest в проекте нет.
