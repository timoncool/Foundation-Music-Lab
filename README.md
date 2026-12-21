> [!WARNING]
> **Проект больше не поддерживается.** Для генерации музыки на своём компьютере используйте [Ultimate Music Studio](https://github.com/timoncool/YuE2-Studio).

<div align="center">

# Foundation Music Lab

**Портативный AI-генератор музыки со встроенным таймлайн-редактором — Stable Audio, установка в один клик, 100% офлайн.**

[![Stars](https://img.shields.io/github/stars/timoncool/Foundation-Music-Lab?style=flat-square)](https://github.com/timoncool/Foundation-Music-Lab/stargazers)
[![License](https://img.shields.io/github/license/timoncool/Foundation-Music-Lab?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/timoncool/Foundation-Music-Lab?style=flat-square)](https://github.com/timoncool/Foundation-Music-Lab/commits)
[![Downloads](https://img.shields.io/github/downloads/timoncool/Foundation-Music-Lab/total?style=flat-square)](https://github.com/timoncool/Foundation-Music-Lab/releases)

</div>

Улучшенный и оптимизированный под модель Foundation_1 форк [RC Stable Audio Tools](https://github.com/RoyalCities/RC-stable-audio-tools) со встроенным таймлайн-редактором. Портативная русскоязычная версия для Windows.

## Скриншоты

### Генерация музыки
![Генератор](screenshots/generator.png)

### Таймлайн-редактор
![Редактор](screenshots/editor.png)

## Возможности

- Генерация музыки по текстовому промпту (оптимизация под Foundation_1)
- Встроенный таймлайн-редактор треков (мульти-трек до 20 дорожек, drag & drop, экспорт WAV)
- Snap к сетке битов (BPM) и краям сегментов
- Громкость на каждый сегмент (0-200%) с изменением в реальном времени
- Fade-in / Fade-out с визуальными ручками
- Clipboard (Ctrl+C/V/X), дублирование (D), Alt+drag копирование
- Выбор BPM, тональности, количества тактов
- AI стилизация (Style Transfer)
- MIDI-экспорт + визуализация пианоролла
- Спектрограмма
- Загрузка моделей из HuggingFace прямо в интерфейсе

## Системные требования

| Компонент | Минимум | Рекомендуется |
|-----------|---------|---------------|
| OS | Windows 10 x64 | Windows 11 x64 |
| GPU | GTX 1060 6GB | RTX 3060 12GB+ |
| RAM | 8 GB | 16 GB |
| Диск | 5 GB | 10 GB |
| Git | Обязательно | - |

## Совместимость видеокарт

| Серия | CUDA | Поддержка |
|-------|------|-----------|
| GTX 10xx (Pascal) | 11.8 | Базовая |
| RTX 20xx (Turing) | 11.8 | Базовая |
| RTX 30xx (Ampere) | 12.6 | + Flash Attention 2 |
| RTX 40xx (Ada) | 12.8 | + Flash Attention 2 |
| RTX 50xx (Blackwell) | 12.8 | + Flash Attention 2 |

## Установка

1. Установите [Git](https://git-scm.com/downloads) если ещё не установлен
2. Скачайте архив из [Releases](../../releases) или клонируйте репозиторий:
   ```
   git clone https://github.com/timoncool/Foundation-Music-Lab.git
   ```
3. Запустите `install.bat`
4. Выберите вашу видеокарту
5. Дождитесь завершения установки

## Запуск

Запустите `run.bat` — приложение откроется в браузере автоматически.

При первом запуске выберите и скачайте модель в интерфейсе (вкладка "Загрузка моделей").

## Обновление

Запустите `update.bat` для обновления приложения и библиотеки.

## Структура папок

```
Foundation-Music-Lab/
├── app.py              — основной файл приложения
├── editor/             — таймлайн-редактор
├── install.bat          — установщик
├── run.bat              — запуск
├── update.bat           — обновление
├── python/              — портативный Python (создаётся при установке)
├── RC-stable-audio-tools/ — библиотека (клонируется при установке)
├── models/              — модели HuggingFace
├── generations/         — сгенерированные аудио
├── cache/               — кэш
└── temp/                — временные файлы
```

## Полная изоляция

Приложение полностью изолировано:
- Портативный Python 3.10.11 (не требует установки в систему)
- Все модели, кэш и временные файлы хранятся в папке приложения
- Не загрязняет системные директории
- Можно перенести на другой компьютер простым копированием

## Доступные модели

- **Foundation-1** — универсальная генерация музыки
- **RC Infinite Pianos** — фортепианная музыка
- **Stable Audio Open 1.0** — открытая модель
- **Vocal Textures Main** — вокальные текстуры
- **Audialab EDM Elements** — EDM элементы

## Другие проекты [@timoncool](https://github.com/timoncool)

| Проект | Описание |
|--------|----------|
| [Ultimate Music Studio](https://github.com/timoncool/YuE2-Studio) | Песни с вокалом, каверы и редактирование партитуры |
| [Speech Studio](https://github.com/timoncool/speech-studio) | Озвучка, клонирование голоса и распознавание речи |
| [SuperCaption Qwen3-VL](https://github.com/timoncool/SuperCaption_Qwen3-VL) | Портативное описание изображений |
| [VideoSOS](https://github.com/timoncool/videosos) | AI-видеопродакшн в браузере |

## Авторы

- **Nerual Dreming** ([t.me/nerual_dreming](https://t.me/nerual_dreming)) — [neuro-cartel.com](https://neuro-cartel.com) | основатель [ArtGeneration.me](https://artgeneration.me)
- **Нейро-Софт** ([t.me/neuroport](https://t.me/neuroport)) — репаки и портативки нейросетей
- **RoyalCities** — оригинальный проект RC-stable-audio-tools
- **Stability AI** — модель Stable Audio

## Поддержать автора

Я создаю опенсорс софт и занимаюсь исследованиями в области ИИ. Большая часть всего, что я делаю, находится в открытом доступе. Ваши пожертвования позволяют мне создавать и исследовать больше, не отвлекаясь на поиск еды для продолжения существования =)

> **Проект больше не поддерживается.** [Скачать Ultimate Music Studio →](https://github.com/timoncool/YuE2-Studio/releases/latest)

<!-- donate:start -->
<p>
<a href="https://app.lava.top/products/b2b5622d-76aa-4f3f-a551-863974877dc5/46fa7e6f-7a34-4c7c-b171-fab47d03eae0?currency=USD"><img src="https://raw.githubusercontent.com/timoncool/timoncool/main/.github/donate/ru-lava-button-0bfddc4f.svg" alt="Из любой страны, в том числе из Китая. Разовый донат · Ежемесячная поддержка. Visa · Mastercard · Apple Pay · PayPal · JCB · Diners Club · Discover · PIX · SEPA · iDEAL / Wero · Bancontact · MB WAY · «Мир» · СБП" width="450"></a>&nbsp;&nbsp;<a href="https://boosty.to/neuro_art"><img src="https://raw.githubusercontent.com/timoncool/timoncool/main/.github/donate/ru-boosty-button-48d10290.svg" alt="Из России, Беларуси и СНГ. Ежемесячная подписка. Visa / Mastercard из любой страны (USD, EUR) · карты РФ («Мир») · СБП · SberPay" width="370"></a>
</p>
<p>
<a href="https://github.com/timoncool/timoncool/blob/main/DONATE.ru.md"><b>Все способы поддержки с инструкциями</b></a>
</p>
<!-- donate:end -->
